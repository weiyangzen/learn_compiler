# Research: sources/linux/drivers/net/ethernet/sfc/falcon/nic.c

## Purpose
This source provides generic NIC support shared by Falcon architecture implementations: coherent DMA buffer allocation, self-test event/IRQ triggers, interrupt registration/teardown, ethtool register dump sizing/collection, ethtool statistic description, and conversion of DMA statistics buffers into `u64` counters.

## Important APIs/Data Structures
Public functions include `ef4_nic_alloc_buffer()`, `ef4_nic_free_buffer()`, `ef4_nic_event_present()`, `ef4_nic_event_test_start()`, `ef4_nic_irq_test_start()`, `ef4_nic_init_interrupt()`, `ef4_nic_fini_interrupt()`, `ef4_nic_get_regs_len()`, `ef4_nic_get_regs()`, `ef4_nic_describe_stats()`, and `ef4_nic_update_stats()`.

Private data structures are `struct ef4_nic_reg` and `struct ef4_nic_reg_table`, used with revision macros to describe register dump coverage. Static arrays `ef4_nic_regs[]` and `ef4_nic_reg_tables[]` list individual CSRs and table regions using constants from `farch_regs.h`.

## Control Flow
Buffer allocation uses `dma_alloc_coherent()` and records host/DMA address and length; free reverses it if allocated. Event and IRQ tests reset CPU markers, issue a write memory barrier, then call NIC-type generation callbacks. Interrupt initialization selects legacy or MSI/MSI-X based on `EF4_INT_MODE_USE_MSI()`, optionally creates an RFS CPU rmap, requests IRQs per channel, and unwinds partial setup on failure. Finalization frees the rmap and all requested IRQs.

Register dump length and collection iterate the static register and table lists, filtering each entry by `efx->type->revision`. Table reads choose 32-bit CSR/SRAM, 64-bit SRAM, 128-bit table, or interleaved 128-bit table access based on table step. Statistic description walks set bits in a mask and emits defined names. Statistic updates walk enabled descriptors, read 16/32/64-bit little-endian values from the DMA buffer, and either store or accumulate them.

## Dependencies
The file depends on Linux DMA, interrupts, PCI, CPU rmap, seq/ethtool helpers, and driver headers `net_driver.h`, `bitfield.h`, `efx.h`, `nic.h`, `farch_regs.h`, `io.h`, and `workarounds.h`. It uses register constants from `farch_regs.h` and I/O helpers from `io.h`.

## Integration Points
Probe and teardown paths use the DMA buffer helpers for interrupt status and statistics buffers. Self-test code uses event and IRQ test start helpers plus CPU marker accessors in `nic.h`. Device open/close paths use interrupt init/fini. Ettool `get_regs`, `get_sset_count`, and stats paths depend on register dump and stats helpers. NIC-type callback tables provide IRQ handlers and test-generation methods.

## Risks
Interrupt setup must unwind exactly the IRQs already registered; mismatched channel state can leak IRQs or free unrequested ones. Register dump arrays must exclude write-only, read-clear, indirect, or huge regions unless explicitly handled. The `void *buf` pointer arithmetic relies on compiler extensions. Statistics descriptors must match the DMA buffer layout and endian width exactly. RFS rmap setup is conditional, so errors in that path may only appear with `CONFIG_RFS_ACCEL`.

## Test/Build Signals
Build signals include successful references to all register constants and callback members. Runtime signals include coherent buffer allocation success, MSI/MSI-X and legacy interrupt registration, self-test IRQ/event CPU markers changing, ethtool register dump length matching output size, and stable ethtool statistics. Error-path tests should exercise partial IRQ registration failure and CPU rmap allocation failure.
