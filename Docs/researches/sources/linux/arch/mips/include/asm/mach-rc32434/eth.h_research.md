# Research: sources/linux/arch/mips/include/asm/mach-rc32434/eth.h

## Purpose
Defines platform-facing data structures and companion constants that describe board topology, firmware tables, DMA descriptors, register blocks, or platform metadata. The header is a schema contract shared by architecture code and drivers.

## Important APIs/Data Structures
Key structures: `struct eth_regs`.
Representative macros/constants: `__ASM_RC32434_ETH_H`, `ETH0_BASE_ADDR`, `ETH_INT_FC_EN`, `ETH_INT_FC_ITS`, `ETH_INT_FC_RIP`, `ETH_INT_FC_JAM`, `ETH_INT_FC_OVR`, `ETH_INT_FC_UND`, `ETH_INT_FC_IOC`, `ETH_FIFI_TT_TTH_BIT`, `ETH_FIFO_TT_TTH`, `ETH_ARC_PRO`.

## Control Flow
Most control flow is indirect: producer code fills the structures or programs the described registers, while consumer code reads fields, iterates arrays, or follows descriptor chains based on the published layout and flag bits.

## Dependencies
Depends on included type headers and, where present, adjacent platform headers that define nested structures or subsystem-specific field types.

## Integration Points
Integration points include early platform discovery, device registration, DMA engine setup, PCI or interrupt routing, and peripheral driver configuration that relies on exact field offsets and bit definitions.
This register map integrates tightly with the RC32434 DMA descriptor format because Ethernet RX/TX completion state is expressed in the descriptor `devcs` field defined here.

## Risks
Layout mistakes are high impact because these headers often mirror firmware tables or memory-mapped hardware. Risks include packing mismatches, stale bit definitions, and misuse of flags that only apply to certain board revisions or SoC generations.

## Test/Build Signals
Build signal is successful compilation of code initializing or consuming the structures and macros. Runtime signals include correct board detection, device enumeration, DMA progress, and register programming on target hardware.
