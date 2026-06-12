# Research: sources/linux/drivers/dma/dw-edma/dw-hdma-v0-core.c

## Purpose
- Implements the backend hardware operations for native DesignWare HDMA v0 controllers within the shared eDMA framework.
- Supports both linked-list and non-linked-list start modes, HDMA interrupt decoding, MSI programming, and debugfs hookup.

## Important APIs/Data Structures
- Backend operations are centered on `dw_hdma_v0_core_off()`, `dw_hdma_v0_core_ch_count()`, `dw_hdma_v0_core_ch_status()`, `dw_hdma_v0_core_handle_int()`, `dw_hdma_v0_core_start()`, and `dw_hdma_v0_core_ch_config()`.
- LL programming uses `dw_hdma_v0_write_ll_data()`, `dw_hdma_v0_write_ll_link()`, `dw_hdma_v0_core_write_chunk()`, and `dw_hdma_v0_sync_ll_data()`.
- Separate start paths `dw_hdma_v0_core_ll_start()` and `dw_hdma_v0_core_non_ll_start()` implement the two execution modes selected by the common core’s channel configuration.

## Control Flow
- Probe registration installs this backend via `dw_hdma_v0_core_register()`, after which the common core delegates all hardware operations through the ops table.
- `dw_hdma_v0_core_off()` iterates over every possible channel pair, masks stop/abort interrupts, clears them, and disables both write and read channel enables.
- In LL mode, `dw_hdma_v0_core_ll_start()` writes the chunk to LL memory, enables the channel on first use, configures interrupt delivery, enables link-list mode, programs LLP, sets consumer-cycle state, and rings the doorbell.
- In non-LL mode, `dw_hdma_v0_core_non_ll_start()` directly programs SAR/DAR/transfer size and a simpler interrupt/control configuration before starting the doorbell.
- Interrupt handling scans only the channels assigned to the current IRQ mask and dispatches stop and abort conditions back into the common-core completion logic.

## Dependencies
- Depends on the common eDMA core, HDMA v0 register definitions, debugfs helpers, and 64-bit MMIO helpers.
- Uses the same `DW_EDMA_CHIP_LOCAL` distinction as the eDMA backend when deciding whether to add remote interrupt enables and whether LL memory requires explicit readback synchronization.

## Integration Points
- Serves as the backend selected by `dw-edma-core.c` when the transport reports `EDMA_MF_HDMA_NATIVE`.
- Its support for `chan->non_ll` is driven by PCIe/front-end decisions about whether valid LL memory exists.
- Exposes debugfs via `dw_hdma_v0_debugfs_on()` to complement the main data path.

## Risks
- The header-derived register API is simpler than the eDMA v0 backend, but mode bifurcation between LL and non-LL start remains a major correctness point.
- `dw_hdma_v0_core_db_offset()` currently returns `~0`, meaning interrupt-emulation support is intentionally incomplete for this backend; callers must not assume parity with eDMA v0 there.
- Stop/abort bits are per-channel direct reads rather than shared status bitmaps, so IRQ-mask accounting must stay aligned with channel allocation.

## Test/Build Signals
- Build success ensures the backend still matches the shared ops interface and HDMA register header.
- Runtime signals include successful probe on native HDMA map formats, correct operation in non-LL fallback mode, and functioning debugfs channel register dumps.
- Good regressions cover local versus remote interrupt enable bits, LL versus non-LL transfers, and stop/abort completion behavior.
