# Research: sources/linux/drivers/ata/pata_hpt3x2n.c

## Purpose
- Implements libata support for HighPoint HPT371N/HPT372N/HPT302N controllers, focusing on UDMA133-era parts with a dynamic DPLL/PCI clock source.
- Handles the controller’s central quirk: transfers may need clock-source switching depending on write direction, PCI bus speed, and active channel.

## Important APIs and Data Structures
- `struct hpt_clock hpt3x2n_clocks[]` is the fixed 66 MHz DPLL timing table used for all supported transfer modes.
- Core helpers are `hpt3x2n_find_mode()`, `hpt3x2n_set_mode()`, `hpt3x2n_set_clock()`, `hpt3x2n_use_dpll()`, `hpt3x2n_qc_defer()`, and `hpt3x2n_qc_issue()`.
- `hpt3xxn_port_ops` and `hpt372n_port_ops` differ mainly by the `hpt372n_filter()` SATA bridge mode filter.
- Host `private_data` stores bitflags such as `PCI66` and `USE_DPLL`, making clock-source state part of request scheduling.

## Control Flow
- `hpt3x2n_init_one()` validates device/revision combinations, configures PCI-side latency/cache knobs, determines the effective PCI clock, calibrates the DPLL, and selects the correct libata port template.
- `hpt3x2n_pre_reset()` verifies enable bits, resets the channel state machine, clears interrupt prediction bits, and then uses `ata_sff_prereset()`.
- Per-device PIO and DMA setup both funnel into `hpt3x2n_set_mode()`, which masks and writes only the relevant timing fields for the requested mode.
- The request path is unusual: `hpt3x2n_qc_defer()` blocks issue if switching DPLL state would conflict with an active peer port, and `hpt3x2n_qc_issue()` performs the actual clock-source transition immediately before `ata_bmdma_qc_issue()`.
- `hpt3x2n_bmdma_stop()` adds post-DMA cleanup for the later DMA engine generation.

## Dependencies
- Uses PCI config space, MMIO BMDMA register access, libata BMDMA helpers, and ATA identify helpers.
- Relies on firmware/BIOS register programming being readable enough to infer cable state and clock measurement data.

## Integration Points
- Integrates with libata through `ATA_BMDMA_SHT(DRV_NAME)`, `ata_bmdma_port_ops`, and normal PCI host activation.
- Integrates with concurrent libata scheduling through `qc_defer`, which is critical because clock-source changes are shared across channels.
- Uses `ata_id_is_sata()` filtering to suppress unsupported UDMA/MWDMA combinations on Marvell-bridged SATA devices behind these PATA controllers.

## Risks
- The driver stores mutable clock-source policy in `host->private_data`; mistakes there affect both ports and can create cross-port races or underclocked transfers.
- DPLL calibration and PCI clock measurement are hardware-specific heuristics. Failures here can silently select the wrong timing band.
- The TODO in the header about PLL policy reflects a real maintenance risk: the current decision policy is intentionally conservative rather than fully characterized.

## Test/Build Signals
- Build success requires the PCI driver, the port-op tables, and optional PM resume path to compile cleanly.
- Runtime signals include version logging, controller mode selection based on revision, and libata request deferrals when clock switching would conflict with an active alternate port.
- There are no dedicated tests in the source; confidence comes from successful probe, transfer-mode negotiation, and stable mixed-channel DMA behavior.
