 # Large File Ingest Notes

- -move files to fedora server
- come up with way to kick off
- ftp file to fedora production

## **Process**

- **ssh to production fedora       **
- **sudo su** – tomcat (become tomcat user- note spaces before and after tomcata)
  - cd-  /mnt/hydra/staging/tempfiles\

- **sftp**  **useraccount****@liblunap1.private** - sftp to luna server
- **cd /mnt/isilon/scholar@uc/woodman/SCHOLAR\_UPLOADS/**
- **get**  **filename** _(no autocomplete)_
- **exit SFTP**
- **login to Scholar.uc.edu as repo manager (production)**
- Make Dummy file on local workstation- (small, but same name)
- **echo "test" > **** dummy file name**
- **Select dummy file**  **from local**
- Attach dummy file to work
- Then navigate to file show page
- (As tomcat user)
- Then to console **, run Glen&#39;s script with parameters on one line**
  - Script Location: Git (scholar-fedora-ingest)
  - If updated version is needed,  Move to server: on Git, go to raw , copy- **wget**  _paste in raw script_
- _./ingest-file.sh (Change script  to executable (.sh))_
  - (Notes-Glenn&#39;s Script- Parameters)
    - sufia filename PID, (have sufia: in front of it, make sure  have entire PID of file, not work)
> ex: sufia:_PID_
    - Filename (same as dummy)
    - Mime-type: (for mov files) video/quicktime
    - Fedora: user
    - Fedora: password
- Enter (deletes file attached and replaces with local file)
- Should see messages &quot;delete datastream&quot;… &quot;creating new content stream&quot;
- Go to production **web** server: change to curate…
- sudo su -curate
- cd /srv/apps/curate_uc
- _enter export PATH to gem:_
- **export PATH=$PATH:srv/apps/.gem/ruby/2.1.0/bin**
- **bundle exec rails console production**, and follow instructions printed from script
    -confirm file owner email address
    -(background job spawned)
    - on download, will see blank screen as file is moved to fedora to web server
    - console should show new datastream...



## Post Completion:
- (on luna server to compare with characterization)
  - _md5sum _filenname_
- Confirm Download from scholar.uc.edu
- Update spreadsheet on box with new URL, dates, initials
\*might have to do something to change file ownership to user, not repo manager

