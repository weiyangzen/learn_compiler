# Research: sources/linux/drivers/net/fddi/skfp/h/osdef1st.h

## Purpose
This header provides Linux/OS-specific definitions that must be visible before the generic SKFP headers. It selects endian behavior, driver feature macros, buffer counts, descriptor counts, OS-specific descriptor extensions, and the panic/logging adapter.

## Important APIs/Data Structures
The header defines endian tags from `<asm/byteorder.h>`, enables `USE_CAN_ADDR`, `MB_OUTSIDE_SMC`, `SYNC`, and `ESS`, and maps `SMT_PANIC()` to `printk()`. It sets receive/transmit buffer counts, SMT buffer count, asynchronous/synchronous TX descriptor counts, and RX descriptor counts including the receive-queue-one erratum workaround.

`struct s_txd_os` and `struct s_rxd_os` extend FORMAC descriptors with a Linux `sk_buff *` and `dma_addr_t`. `AIX_REVERSE()` and `MDR_REVERSE()` are mapped to little-endian CPU conversion helpers.

## Control Flow
The header has no runtime flow, but its compile-time choices decide which code exists. Enabling `ESS` compiles ESS fields and functions, `USE_CAN_ADDR` changes MAC special-frame address selection, and descriptor count macros drive FIFO split and ring sizing.

## Dependencies
It depends on Linux byteorder, `printk()`, `struct sk_buff`, `dma_addr_t`, and little-endian conversion helpers being available through the broader kernel include environment.

## Integration Points
`smc.h` includes this file when PCI builds define `OSDEF`. `fplustm.h` consumes the descriptor extension structs and endian macros. `ess.c`, `fddimib.h`, and `sba.h` compile ESS support because this header enables it. `drvfbi.c` and `fplustm.c` are affected by canonical-address selection.

## Risks
Feature macros in this file alter structure layout and behavior globally, so all SKFP objects must be compiled with the same header view. `SMT_PANIC()` only logs under Linux rather than necessarily stopping execution, which can let serious hardware conditions continue. Descriptor counts affect hardware FIFO allocation; invalid changes can under-size rings or violate ASIC workarounds.

## Test/Build Signals
Build should verify Linux kernel types are visible and descriptor extension sizes satisfy HWM requirements. Runtime checks should cover DMA mapping/unmapping fields, endian conversion of descriptors/MDR values, ESS-enabled RAF support, canonical address behavior, and RX descriptor count erratum handling.
