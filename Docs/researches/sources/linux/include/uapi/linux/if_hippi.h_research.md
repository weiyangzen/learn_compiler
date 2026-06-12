# Research: sources/linux/include/uapi/linux/if_hippi.h

## Purpose
This header defines HIPPI network interface constants, statistics, framing headers, SNAP encapsulation, and composite HIPPI header layout for UAPI consumers.

## Important APIs and Data Structures
Constants include `HIPPI_ALEN`, `HIPPI_HLEN`, `HIPPI_DATA_LEN`, `HIPPI_FRAME_LEN`, `HIPPI_EXTENDED_SAP`, and `HIPPI_UI_CMD`. `struct hipnet_statistics` records legacy device statistics. `hippi_fp_hdr`, `hippi_le_hdr`, `hippi_snap_hdr`, and `hippi_hdr` describe framing, LE, SNAP, and full headers.

## Control Flow
Packet parsing reads the fixed HIPPI framing header, then LE and SNAP fields, and dispatches payload based on the SNAP protocol. Statistics structures are read as device counters.

## Dependencies
It includes `<linux/types.h>` and `<asm/byteorder.h>` because header bitfields vary by byte order.

## Integration Points
It integrates with HIPPI network drivers and legacy monitoring or packet-decoding tools.

## Risks
The header uses endian-sensitive bitfields. HIPPI payload sizes are much larger than Ethernet, and address/header assumptions must remain HIPPI-specific.

## Test and Build Signals
Build signals include HIPPI-aware code compiling. Runtime signals include correct header serialization/parsing on both endian modes, statistics reporting, and payload dispatch through SNAP fields.
