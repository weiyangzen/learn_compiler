# Research: sources/linux/drivers/net/wan/fsl_ucc_hdlc.h

## Purpose
`fsl_ucc_hdlc.h` defines the private data structures, QE parameter RAM layout, ring sizes, frame limits, and protocol constants used by the Freescale QUICC Engine UCC HDLC driver.

## Important APIs and Data Structures
`struct ucc_hdlc_param` models the UCC HDLC parameter RAM block. It includes RX/TX internal pointers, maximum receive buffer length, RX/TX state and base addresses, descriptor status/length fields, descriptor pointers, CRC registers, error counters, maximum frame length, receive threshold/count, HDLC address mask, and address compare slots.

`struct ucc_hdlc_private` is the driver's per-device state. It holds TDM and UCC Fast state, device/netdev pointers, NAPI, MMIO register pointers, parameter RAM pointer/offset, mode flags (`tsa`, `hdlc_busy`, `loopback`, `hdlc_bus`), coherent RX/TX data buffers and DMA addresses, coherent BD rings, current/dirty BD pointers, skb tracking arrays, ring sizes, encoding/parity, address mask, clocking, TX lock, and PM backup fields.

Constants define RX/TX ring lengths, clean budget, maximum buffer/frame lengths, MURAM alignment, HDLC header/CRC sizes, ring masks, default HDLC/PPP headers, default address mask/address, QE bus mode flags, CRC mask/preset, and default receive threshold.

## Control Flow
The header has no executable flow, but its fields are populated by `uhdlc_init()`, consumed by TX/RX paths, and cleaned by `uhdlc_memclean()`. The parameter structure is written into MURAM and referenced by UCC firmware/hardware after `QE_ASSIGN_PAGE_TO_DEVICE`. Ring constants drive descriptor initialization, TX wrapping, RX wrapping, and NAPI processing.

## Dependencies
It depends on Linux kernel list/types support and Freescale QE headers for IMMR, QE, UCC, and UCC Fast definitions. It is tightly coupled to the memory layout expected by QUICC Engine HDLC microcode and to big-endian hardware descriptors.

## Integration Points
The header integrates `fsl_ucc_hdlc.c` with QE hardware programming and generic HDLC state. `struct ucc_hdlc_private` is passed as the HDLC device private pointer through `alloc_hdlcdev()`. The parameter RAM structure is shared with the QE device through MURAM, and the constants feed descriptor-ring initialization and packet header handling.

## Risks
This file defines hardware ABI, so structure layout, endianness types, and alignment must not drift. Ring masks assume power-of-two ring lengths. Frame limits are fixed and must remain consistent with allocated coherent buffer sizes and generic HDLC MTU expectations. PM backup fields exist only under `CONFIG_PM`, so suspend/resume code must keep conditional accesses aligned.

## Test and Build Signals
Build signals are successful inclusion by `fsl_ucc_hdlc.c` with QE headers available. Runtime validation should confirm parameter RAM offsets are addressable, ring wrapping works for the configured lengths, default address filtering behaves as expected, and raw/PPP header constants match TX/RX handling.
