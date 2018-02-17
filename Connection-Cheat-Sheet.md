# Finding IP Address
When connected to same Wi-Fi network with Pi,

First run `ifconfig` , then find the broadcast address of wireless network.

If, for example broadcast address is 192.168.43.255 and netmask is 255.255.255.0,

then run, `nmap -sV -p 22 192.168.43.0-255`, this will show all the running host in this network and their operating systems, open ports and services and host names.

# Connecting With SSH
If for example, Pi's IP is 192.168.43.192, 

run `ssh pi@192.168.43.192`, hint: password is same as hotspot password

# Establishing a Remote Desktop
When connected with ssh; at Pi console,

`vncserver :1 -geometry 1024x600 -depth 16 -pixelformat rgb565`

On laptop console,

 `vncviewer 192.168.43.192:5901`,
