# Research: sources/linux/drivers/net/ethernet/sfc/falcon/farch_regs.h

## Purpose
This header is the Falcon/Siena hardware register and descriptor map for the EF4 Falcon architecture driver. It assigns offsets, table strides, row counts, bitfield positions, widths, and enumerated register values for MMIO CSRs, SRAM tables, event structures, descriptor rings, MAC blocks, filters, interrupt state, and RX prefixes.

## Important APIs/Data Structures
The file does not define callable APIs or C structs; it defines the symbolic contract consumed by register access helpers and NIC operations. Important naming families are `FR_*` for register addresses, `FRF_*` for bitfields, `FFE_*` for enumerated field values, `FSF_*` for host-memory structure fields, and `FS_*` for host-memory structure constants. Revision ranges are embedded in names such as `FR_AZ_*`, `FR_AB_*`, `FR_BZ_*`, and `FR_CZ_*`, matching Falcon A, Falcon B, and Siena-style variants.

Key groups include interrupt registers (`INT_EN`, `INT_ADR`, `INT_ISR`), SPI/EEPROM access registers, event queue and timer tables, buffer table definitions, RX/TX descriptor pointer tables, RX/TX descriptor update registers, RX/TX filter tables, RSS registers, MAC statistics DMA registers, GMAC/XMAC/XGXS controls, and RX prefix layout (`FS_BZ_RX_PREFIX_HASH_OFST`, `FS_BZ_RX_PREFIX_SIZE`).

## Control Flow
There is no runtime control flow in this header. Control flow is indirect: driver code builds bitfield values and selects register offsets using these constants, often through bitfield macros and I/O helpers. Revision-tagged constants let callers choose the appropriate address map or register table entries according to the NIC type revision.

## Dependencies
The header is self-contained apart from its include guard. It assumes consumers provide bitfield packing/unpacking machinery and fixed-width integer types through surrounding driver headers. It is used with `bitfield.h`, `io.h`, `nic.c`, and NIC-type code that programs Falcon architecture registers.

## Integration Points
`nic.c` uses this file to build register dump lists and table descriptors. Queue, event, interrupt, filter, MAC, and reset paths use these constants to write descriptor pointer tables, doorbells, timers, RSS indirection, filters, and MAC control fields. Ettool register dumps depend on stable order and revision coverage for user-visible diagnostics.

## Risks
Incorrect offsets or bit widths can silently program the wrong hardware field. Revision-tagged constants are especially risky because a register valid on Falcon A may be moved, removed, or resized on Falcon B or Siena. Wide registers interact with the BIU locking rules in `io.h`, so a caller using a constant with the wrong access width can corrupt adjacent state. Generated-looking register maps also carry risk of copy/paste drift from hardware specifications.

## Test/Build Signals
A successful build validates that all referenced `FR_*`, `FRF_*`, and table dimension macros exist for consumers such as `nic.c`. Runtime signals are hardware-oriented: ethtool register dumps, queue initialization, interrupt delivery, filter programming, link bring-up, and MAC statistics collection all exercise portions of this map. Register tests can catch writable-bit mismatches, but many fields are read-clear, write-only, or hardware-state dependent.
