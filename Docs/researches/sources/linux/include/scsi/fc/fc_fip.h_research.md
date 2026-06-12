# Research: sources/linux/include/scsi/fc/fc_fip.h

## Purpose
`fc_fip.h` defines Fibre Channel over Ethernet Initialization Protocol constants, header layout, opcodes/subcodes, flags, descriptor types, descriptor structures, multicast MAC addresses, and VN2VN timing defaults.

## Important APIs/Data Structures
`struct fip_header` is the packed FIP message header with version, opcode, subcode, descriptor length, and flags. `struct fip_desc` is the common descriptor prefix. Descriptor structs include priority, MAC, FC-MAP, WWN/name, fabric, FCoE size, encapsulated ELS/ILS, VN identifier, keep-alive period, VLAN, FC-4 features, and vendor descriptors.

Enums define discovery, link-service, reset/control, VLAN, VN2VN subcodes, FIP flags, descriptor types, and FKA flags. Constants provide default priority, FC-MAP, keep-alive periods, VN2VN timers, and multicast destination MACs.

## Control Flow
FIP control planes send discovery solicitations/advertisements, VLAN messages, link-service encapsulations, keep-alives, resets, and VN2VN messages using the header and descriptor list. Receivers decode the header version/op/subcode, iterate descriptors by 32-bit word lengths, and use descriptor types to select FCFs, MACs, FC maps, VLANs, and encapsulated FC login data.

## Dependencies
The header includes `scsi/fc/fc_ns.h` for FC-4 feature descriptor fields and uses Ethernet address length, endian types, and packed wire structures.

## Integration Points
FCoE controllers and libfcoe discovery/control code use these definitions before libfc receives normal FC frames. `fcoe_sysfs.h` exposes selected FCF state whose fields correspond to FIP descriptors such as fabric name, switch name, FC-MAP, VFID, MAC, priority, FKA period, and VLAN.

## Risks
Descriptor lengths are in 32-bit words, so byte/word confusion can break parsing. Unknown non-critical and vendor descriptors must be handled according to FIP rules. FIP flags and VN2VN timing constants affect fabric selection and keep-alive behavior, so incorrect interpretation can cause unstable login or link loss.

## Test/Build Signals
Build signals include FCoE/FIP code compiling descriptor casts and constants. Runtime signals include FCF discovery, VLAN discovery, FLOGI/FDISC/LOGO encapsulation, keep-alive handling, VN2VN probe/claim/beacon behavior, and robust parsing of descriptor lists.
