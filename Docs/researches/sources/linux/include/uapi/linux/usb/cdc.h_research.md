# Research: sources/linux/include/uapi/linux/usb/cdc.h

## Purpose
This header exports USB Communications Device Class descriptor layouts, request IDs, notification formats, and NCM/MBIM transfer structures.

## Important APIs/Data Structures
Constants define CDC subclasses and protocols, functional descriptor subtypes, request IDs, ACM and Ethernet capabilities, notification codes, serial-state bits, NCM signatures, datagram formats, NTB formats, and capability flags. Structures include header, call-management, ACM, union, country, Ethernet, MDLM, OBEX, NCM, MBIM, line-coding, notification, speed-change, NTB parameter, NTH, NDP, and datagram pointer entries.

## Control Flow
Enumeration code parses CDC functional descriptors from interfaces. Control paths issue request IDs such as line-coding, control-line-state, Ethernet filter, NCM NTB, and MBIM operations. Data paths parse NCM/MBIM NTB headers and datagram pointer tables.

## Dependencies
It uses Linux fixed-width and endian types and USB descriptor conventions.

## Integration Points
It integrates USB serial ACM drivers, Ethernet-over-USB drivers, NCM/MBIM network drivers, and userspace protocol tools.

## Risks
Structures mirror USB wire formats and include little-endian fields. NCM/MBIM offsets, signatures, and alignment must be validated carefully to avoid malformed-frame parsing bugs.

## Test/Build Signals
Build signals include descriptor parser compilation. Runtime signals include correct CDC device enumeration, line-coding control transfers, and NCM/MBIM frame exchange with valid signatures and lengths.
