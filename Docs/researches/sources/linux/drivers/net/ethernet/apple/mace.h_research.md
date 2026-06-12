# Research: sources/linux/drivers/net/ethernet/apple/mace.h

## Purpose
Provides the Am79C940 MACE Ethernet controller register layout and bit definitions shared by both macio MACE and classic Macintosh MACE drivers.

## Important APIs/Data Structures
`struct mace` models the sparse register map using `REG(x)`, where each byte register is padded by 15 bytes. Important registers include FIFO access, transmit/receive status and frame control, interrupt status/mask, BIU/FIFO/MAC/PHY controls, internal address control, logical address filter, physical address, and error counters. Bit masks define TX status (`UFLO`, `LCOL`, `LCAR`, `RTRY`), RX status (`RS_OFLO`, `RS_FRAMERR`, `RS_FCSERR`, `RS_COUNT`), interrupt events (`RCVINT`, `XMTINT`, `JABBER`, `BABBLE`), reset/configuration (`SWRST`, `PROM`, `ENXMT`, `ENRCV`), port selection, address programming, and test modes.

## Control Flow
The header has no functions. It shapes driver control flow by indicating which register reads clear status, which bits enable/disable interrupts and MAC functions, and how address/multicast writes are sequenced through `IAC`.

## Dependencies
Used by C files that access MACE through volatile MMIO and platform-specific DMA engines. The layout assumes the Apple bus mapping with 16-byte register spacing.

## Integration Points
`mace.c` and `macmace.c` include this header for reset, interrupt handling, multicast programming, address loading, and packet status decoding.

## Risks
Duplicated macro name `XMTSV` appears for both XMTFS and PR status context, which is intentional but can confuse maintainers. Incorrect padding or volatile semantics would break MMIO. Several bits represent hardware-specific hazards, especially reserved test-register controls that must not be enabled casually.

## Test/Build Signals
Compilation of both MACE drivers validates symbol availability. Runtime validation comes from correct reset completion, interrupt masking, TX/RX status decoding, and successful multicast/address filter programming.
