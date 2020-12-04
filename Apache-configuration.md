`/etc/apache2/sites-available/tubecrush.conf `

```apache
<VirtualHost *:80> 
  
    DocumentRoot /var/www/tubecrush/public 
 
        ErrorLog ${APACHE_LOG_DIR}/error.log 
        CustomLog ${APACHE_LOG_DIR}/access.log combined 
 
    LogLevel warn 
 
    <Directory /var/www/tubecrush/public> 
        Options -Indexes 
        AllowOverride All 
    </Directory> 
 
</VirtualHost>
```

Fix permissions

```bash
sudo chown -R www-data /var/www/tubecrush
```