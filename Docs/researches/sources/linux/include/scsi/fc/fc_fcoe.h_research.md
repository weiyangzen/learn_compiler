# Research: sources/linux/include/scsi/fc/fc_fcoe.h

## Purpose
`fc_fcoe.h` defines Fibre Channel over Ethernet frame constants, FCoE header/trailer layouts, default OUI/MAC helpers, and FCoE link error status block fields.

## Important APIs/Data Structures
Constants include default FC-FCoE OUI, deprecated non-FIP FLOGI MAC, FCoE version, header length, and minimum frame size. `struct fcoe_hdr` is the 14-byte FCoE header with version, reserved bytes, and SOF. `struct fcoe_crc_eof` is the packed CRC/EOF trailer. `struct fcoe_fc_els_lesb` stores link error counters.

Helpers include `FC_FCOE_ENCAPS_ID()`, `FC_FCOE_DECAPS_ID()`, `FC_FCOE_DECAPS_VER()`, `FC_FCOE_ENCAPS_VER()`, and `fc_fcoe_set_mac()`.

## Control Flow
Transmit paths construct an Ethernet MAC from FC IDs or FIP-granted state, set the FCoE version, place the SOF in `fcoe_hdr`, append the FC frame, and append CRC/EOF. Receive paths decode version, strip the FCoE header/trailer, and use LESB counters for diagnostics.

## Dependencies
The header uses kernel fixed-width/endian types and Ethernet address length from networking headers through consumers. It includes no implementation code beyond small helpers.

## Integration Points
`fcoe_sysfs.h` stores LESB counters using `struct fcoe_fc_els_lesb`. `fc_frame.h` reserves headroom/tailroom for FCoE headers and trailers. FCoE low-level drivers and libfc transports use this as their frame-format contract.

## Risks
MAC derivation depends on using the correct FC-MAP/OUI and FC destination ID bytes. Version bits live in the upper nibble of `fcoe_ver`; incorrect shifts can break frame recognition. Reserved fields must be zeroed on transmit and ignored on receive.

## Test/Build Signals
Build signals include FCoE transport code compiling against the header/trailer structs. Runtime signals include correct FCoE frame parsing, CRC/EOF processing, MAC derivation, and LESB counter reporting through sysfs or ELS.
