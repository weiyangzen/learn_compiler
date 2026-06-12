# Research: sources/linux/drivers/dma/dw-edma/dw-edma-v0-core.c

## Purpose
- Implements the backend hardware operations for DesignWare eDMA v0 style controllers, including legacy viewport mode, unroll mode, and HDMA-compatible register variants.
- Provides the `dw_edma_core_ops` methods that the common core uses to disable hardware, count channels, configure MSI, start linked-list transfers, and decode interrupts.

## Important APIs/Data Structures
- Register access is abstracted through macros like `SET_RW_32`, `GET_CH_32`, and helper accessors `__dw_regs()` / `__dw_ch_regs()`.
- Interrupt-facing helpers include `dw_edma_v0_core_status_done_int()`, `dw_edma_v0_core_status_abort_int()`, and `dw_edma_v0_core_handle_int()`.
- Linked-list programming uses `dw_edma_v0_write_ll_data()`, `dw_edma_v0_write_ll_link()`, `dw_edma_v0_core_write_chunk()`, and `dw_edma_v0_sync_ll_data()`.
- Runtime backend entry points are `dw_edma_v0_core_off()`, `dw_edma_v0_core_ch_count()`, `dw_edma_v0_core_ch_status()`, `dw_edma_v0_core_start()`, `dw_edma_v0_core_ch_config()`, and `dw_edma_v0_core_register()`.

## Control Flow
- Probe-side backend registration is a single assignment in `dw_edma_v0_core_register()`, after which the common core calls through the ops table.
- `dw_edma_v0_core_off()` masks and clears interrupts for both directions and disables both engines to force an idle baseline.
- Transfer start writes chunk LL entries into local memory or remote I/O space, optionally enables the engine and per-channel power bits on first use, unmasks done/abort and linked-list-error reporting, programs the LLP registers, then rings the direction-specific doorbell.
- Interrupt handling reads done/abort status bitmaps for the requested direction, intersects them with the IRQ’s channel mask, clears each bit, and dispatches back into the common core’s done/abort handlers.
- MSI channel configuration populates per-channel done/abort MSI address and data registers, accounting for paired even/odd channel data packing.

## Dependencies
- Depends on the common eDMA core types and callbacks, v0 register definitions, debugfs hookup, and split 64-bit MMIO helpers.
- Relies on `chip->mf` to choose between legacy viewport accesses, unrolled register mode, and HDMA-compatible register extras.

## Integration Points
- Serves as the hardware backend for the generic `dw-edma-core.c` logic when `mf` indicates eDMA legacy, eDMA unroll, or HDMA compatibility mode.
- Exposes optional interrupt-emulation support through `ack_emulated_irq` and the chosen doorbell-related status offset.
- Integrates debugfs by delegating to `dw_edma_v0_debugfs_on()`.

## Risks
- Legacy viewport mode multiplexes channel context through a shared selector protected by a raw spinlock; missing or reordered locking would corrupt cross-channel register accesses.
- Linked-list format is hardware-visible and differs between local memory and remote I/O writes, so endianness or access-width mistakes would be catastrophic.
- First-chunk startup has several one-time side effects including engine enable, power enable, interrupt mask setup, and LLP programming; partial failure here can leave channels in confusing intermediate states.
- The doorbell emulation acknowledgment path intentionally writes zero to `int_clear`; backend behavior changes there could break shared IRQ handling.

## Test/Build Signals
- Build success ensures the backend still satisfies `struct dw_edma_core_ops` and matches the v0 register header.
- Runtime signals include successful channel count detection, transfer completion, abort handling, and debugfs register visibility in both legacy and unroll modes.
- Good regressions include local versus remote memory-backed LL writes, legacy viewport concurrency, MSI data packing for even/odd channels, and interrupt-emulation behavior.
