# Research: sources/linux/drivers/net/ethernet/apple/bmac.h

## Purpose
Defines register offsets and bit masks for the Apple Big Mac Ethernet controller used by `bmac.c`. It is the hardware contract for MMIO accesses, interrupt decoding, transmit/receive configuration, address filtering, and controller reset.

## Important APIs/Data Structures
The file exports no functions or C structures. Its important data is symbolic register layout: global/XIF registers, FIFO controls, MIF/SROM controls, status and interrupt masks, TX control/counter registers, RX control/counter registers, multicast hash registers, and address filter registers. Key masks include `DisableAll`, `EnableNormal`, `RxErrorMask`, `TxErrorMask`, `TxMACEnable`, `RxMACEnable`, `RxPromiscEnable`, `RxHashFilterEnable`, and `EnableAllCompares`.

## Control Flow
There is no executable control flow. Control comes from `bmac.c` choosing these constants while probing, resetting, configuring RX/TX, reading counters, and changing multicast state. Reads from `STATUS` are significant because the comment notes that reading clears it, so interrupt paths must treat the value as consumable state.

## Dependencies
Used by PowerPC BMAC driver code that performs little-endian MMIO through `in_le16` and `out_le16`. The constants assume the Big Mac register map and do not abstract across other MACs.

## Integration Points
`bmac.c` includes this file directly for every hardware operation. The interrupt masks integrate with Linux IRQ handlers; RX/TX configuration bits integrate with `net_device` open/close and multicast operations; SROM constants support station-address retrieval.

## Risks
Wrong bit definitions can cause destructive hardware behavior, especially interrupt masking and reset bits. Some comments mark unknown or inferred registers, so maintenance depends on preserving observed behavior. Status bits that clear on read can be lost if diagnostic code reads them outside the primary interrupt path.

## Test/Build Signals
The header is validated by compiling `bmac.c`. Runtime evidence is indirect: successful reset, interrupts, multicast filtering, and error counter updates indicate the register map remains compatible with target BMAC hardware.
