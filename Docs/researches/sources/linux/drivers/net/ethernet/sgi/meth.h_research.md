# Research: sources/linux/drivers/net/ethernet/sgi/meth.h

## Purpose
This header defines SGI O2 MACE Ethernet descriptor formats, ring sizes, packet-buffer constants, register bit masks, interrupt bits, TX/RX status flags, MDIO constants, PHY IDs, and pointer helpers used by `meth.c`.

## Important APIs/Data Structures
Key structures are `tx_status_vector`, `tx_packet_hdr`, `tx_cat_ptr`, `tx_packet`, `rx_status_vector`, and `rx_packet`. Constants include `TX_RING_ENTRIES`, `RX_RING_ENTRIES`, `METH_RX_BUFF_SIZE`, `METH_RX_HEAD`, MAC control flags such as `METH_PHY_FDX` and `METH_PROMISC`, DMA control flags, interrupt masks, RX/TX status masks, and `ADVANCE_RX_PTR(x)`.

## Control Flow
The header contains no function-level flow, but its bitfield layouts define how `meth.c` prepares TX descriptors and interprets hardware-written RX/TX status. `ADVANCE_RX_PTR()` implements ring wrap for the fixed RX ring size.

## Dependencies
The header uses kernel integer types and `BIT()` macros that are available from the including C file's kernel headers. It is tightly coupled to MACE Ethernet hardware layout and the direct register programming in `meth.c`.

## Integration Points
`meth.c` uses these definitions to allocate rings, program descriptor headers, parse RX status, clear interrupts, detect fatal errors, perform MDIO operations, and decide multicast/promiscuous MAC modes.

## Risks
The file uses C bitfields for hardware descriptor formats, which can be sensitive to compiler, endianness, and ABI assumptions. Several comments flag uncertainty in hardware behavior, so changes should be validated on SGI O2 hardware or accurate emulation.

## Test/Build Signals
Build signals include successful inclusion from `meth.c` with all kernel macros/types defined. Runtime validation should check TX descriptor interpretation, RX valid/error flags, interrupt clearing, and ring pointer wrap behavior.
