# Research: sources/linux/include/uapi/linux/if_fddi.h

## Purpose
This header defines FDDI link-layer sizes, frame-control bit masks, LLC/SNAP header structures, and the complete FDDI header layout for UAPI consumers.

## Important APIs and Data Structures
`FDDI_K_*` constants define address, header, minimum, and maximum data lengths. `FDDI_FC_K_*` masks and values describe class, address length, format, and control ranges. Structures include `fddi_8022_1_hdr`, `fddi_8022_2_hdr`, `fddi_snap_hdr`, and `fddihdr`.

## Control Flow
Packet parsing reads the FDDI frame-control byte, destination/source addresses, then an LLC or SNAP header depending on the encapsulation. Header-size constants guide payload offset calculation.

## Dependencies
It includes `<linux/types.h>`.

## Integration Points
It integrates with FDDI network drivers, packet capture tools, and protocol decoders supporting legacy FDDI media.

## Risks
Frame-control values determine interpretation, so consumers must validate format/control bits. FDDI MTU and header sizes differ from Ethernet despite six-byte addresses.

## Test and Build Signals
Build signals include FDDI-aware code compiling. Runtime signals include correct frame-control decoding, LLC/SNAP parsing, and payload length validation against FDDI bounds.
