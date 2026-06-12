# Research: sources/linux/drivers/net/wan/farsync.h

## Purpose
`farsync.h` defines the public FarSync driver interface shared with user space and the driver implementation. It names the driver/devices, declares private ioctl command numbers, and fixes the ABI layout for firmware download, configuration, status, card state, protocol, modem-signal, and T1/E1 settings.

## Important APIs and Data Structures
The user-facing command API is built around `FSTWRITE`, `FSTCPURESET`, `FSTCPURELEASE`, `FSTGETCONF`, and `FSTSETCONF`, all allocated from `SIOCDEVPRIVATE`. `struct fstioc_write` carries a firmware or memory-write size, offset, and flexible payload.

`struct fstioc_info` is the main status/configuration ABI. Its `valid` mask determines which fields are meaningful. It includes card identity and state, firmware version, selected line interface, protocol mode, clocking, line speed, V.24 input/output bits, cable/clock status, debug flags, phase inversion, and TE1 line configuration/status counters such as framing, coding, loop mode, LOS, RRA, AIS, CRC count, and attenuation.

Constants define valid masks (`FSTVAL_*`), card types (`FST_TYPE_*`), card families (`FST_FAMILY_*`), firmware/card states (`FST_UNINIT` through `FST_IFAILED`), physical interfaces (`V24`, `X21`, `V35`, `T1`, `E1`, etc.), protocol values (`FST_RAW`, `FST_GEN_HDLC`), clock selection, modem status bits, output signal bits, card mode bits, and TE1-specific enums.

## Control Flow
This header has no executable flow, but it strongly shapes ioctl control flow in `farsync.c`. User space issues `FSTWRITE` while the card is held in reset to download firmware, then uses `FSTCPURELEASE` to start it. `FSTGETCONF` reads `struct fstioc_info` and the valid mask after the driver checks firmware state. `FSTSETCONF` accepts selected fields, especially debug and card identification behavior, while generic WAN ioctls handle most line settings.

## Dependencies
The definitions assume Linux socket ioctl numbering and generic WAN/HDLC user-space types that understand FarSync private commands. Numeric values overlap with firmware shared-memory conventions, so they are not arbitrary constants: driver and firmware must agree on card state, interface type, modem bit, and TE1 configuration values.

## Integration Points
The header integrates with `farsync.c` private ioctl handling and with user-space management tools that reset the card, download firmware, query line state, and adjust configuration. `FST_USER_VERSION` is used for driver identification. The protocol and interface constants bridge generic Linux WAN settings with the firmware-visible fields in the card shared-memory block.

## Risks
This is an ABI header: changing field order, field size, command numbers, or constant values would break existing user-space tools and/or firmware expectations. `struct fstioc_info` mixes `unsigned long`, integer, byte, and short fields, so ABI compatibility across user-space bitness and structure packing should be treated carefully. The header also contains a duplicate `OPSTS_LL` definition, which is harmless if identical but signals that edits need extra review.

## Test and Build Signals
Build signals are successful inclusion from `farsync.c` and external users with no duplicate or missing symbol errors. Functional signals are correct private ioctl decoding, correct `valid` masks from `FSTGETCONF`, successful firmware download bounds checking with `struct fstioc_write`, and preservation of expected numeric values in user-space tooling and firmware logs.
