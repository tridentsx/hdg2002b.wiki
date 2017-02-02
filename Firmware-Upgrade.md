

#Create an upgrade file

tar cvf afg.upk.tar ./package

tar cvzf afg.upk.tar.bz ./afg.upk.tar

cd /

gpg --passphrase afg369 -c /mnt/sd/tmp/afg.upk.tar.bz

cd /mnt/sd/tmp

cp afg.upk.tar.bz.gpg afg_test.upk
