# Research: sources/linux/drivers/ata/ahci_mvebu.c

## Purpose
`ahci_mvebu.c` is the Marvell EBU SoC AHCI glue driver. It configures MBUS address windows for Armada 380, applies vendor-specific deadlock and suspend quirks, and overrides engine-stop behavior to preserve `PxFBS` across a known Marvell erratum.

## Important APIs/Data Structures
- `struct ahci_mvebu_plat_data`: per-compatible configuration hook and optional AHCI host flags.
- `ahci_mvebu_mbus_config()`: maps DRAM chip-select windows into the controller’s AHCI window registers.
- `ahci_mvebu_regret_option()`: sets a vendor-specific “regret” bit to avoid deadlock on unanswered requests.
- `ahci_mvebu_armada_380_config()` and `ahci_mvebu_armada_3700_config()`: SoC-specific init callbacks.
- `ahci_mvebu_stop_engine()`: erratum workaround that saves and restores `PORT_FBS` when stopping the engine.
- PM hooks: `ahci_mvebu_suspend()` and `ahci_mvebu_resume()`.

## Control Flow
Probe gets match data, obtains generic AHCI resources, merges per-SoC flags into `hpriv->flags`, stores match data in `hpriv->plat_data`, enables generic resources, replaces `hpriv->stop_engine` with the Marvell workaround, runs the SoC-specific `plat_config()` callback, and activates the host.

The Armada 380 path optionally programs MBUS windows from `mv_mbus_dram_info()` and sets the vendor-specific regret option. The Armada 3700 path only toggles a vendor bit in a vendor-specific register. Suspend uses `ahci_platform_suspend_host()`. Resume reruns `plat_config()` before `ahci_platform_resume_host()` so vendor registers are restored after power events.

## Dependencies
- Generic AHCI platform framework.
- Marvell MBUS API via `mv_mbus_dram_info()`.
- Common AHCI register definitions for `PORT_CMD` and `PORT_FBS`.

## Integration Points
- Reuses the generic port ops but swaps in a host-level `stop_engine` override via `hpriv`.
- Device-tree match data is the main policy channel for choosing configuration routines and flags such as `AHCI_HFLAG_SUSPEND_PHYS`.
- The resume path depends on the `plat_config` callback being idempotent.

## Risks
- The `ahci_mvebu_stop_engine()` erratum workaround directly changes the engine-stop semantics expected by generic AHCI code.
- MBUS window setup is critical for DMA reachability; incorrect chip-select programming can break all I/O.
- Armada 3700 and 380 diverge early in init, so edits that assume one register model for both would be dangerous.

## Test/Build Signals
- Registration signals are `module_platform_driver(ahci_mvebu_driver)` and `ahci_mvebu_of_match[]`.
- PM handlers are only compiled under `CONFIG_PM_SLEEP`.
- Runtime validation includes successful MBUS discovery on Armada 380, stable engine stop/start with FBS-enabled configurations, and correct suspend/resume reprogramming.
