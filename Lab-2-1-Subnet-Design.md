# Create VLANs

Edit mode: type 'enable'
check for the # symbol (ie: east-csw-01#)
type 'configure terminal' for config mode
type 'interface range FastEthernet 0/x-y' where x-y is the range of ports you want
type 'switchport access vlan y' where y is the vlan number defined in the settings

'access' can be thought of like a single railroad track, always going one way or the other. 
'trunk' can be thought of like branching railroad tracks, able to converse between eachother.

# Enable Routing for Core Switches
Inside of config mode:
'ip routing'
'interface vlan x' where x is the specified vlan number
'ip address x.x.x.x y.y.y.y' where x.x.x.x is the ipv4 address, and y.y.y.y is the subnet mask