# Research: sources/linux/drivers/ata/ahci_dwc.c

## Purpose
`ahci_dwc.c` is a Synopsys DWC AHCI platform driver that adds capability sanitization, timer recalibration, per-port DMA transaction tuning from device tree, and an overridable platform-specific init/reinit/clear layer on top of the generic AHCI platform resource model.

## Important APIs/Data Structures
- `struct ahci_dwc_plat_data`: per-compatible hooks and flags for initialization, reinitialization, and cleanup.
- `struct ahci_dwc_host_priv`: stores the selected platform data, owning `platform_device`, cached `TIMER1MS` value, and cached per-port `DMACR` values.
- `ahci_dwc_get_resources()`: allocates the DWC-private state, resolves platform data from match data, and gets generic AHCI resources.
- `ahci_dwc_check_cap()`: reads DWC capability registers and removes unsupported PMP, CPD, or FBS bits from the saved generic AHCI capability view.
- `ahci_dwc_init_timer()`: recomputes the 1 ms timer from the `aclk` rate when CCC or DevSleep features are present.
- `ahci_dwc_init_dmacr()`: parses `snps,tx-ts-max` and `snps,rx-ts-max` per child port node and programs/caches `AHCI_DWC_PORT_DMACR`.
- Host lifecycle helpers: `ahci_dwc_init_host()`, `ahci_dwc_reinit_host()`, `ahci_dwc_clear_host()`.

## Control Flow
Probe uses `ahci_dwc_get_resources()` to assemble generic and DWC-private state, then `ahci_dwc_init_host()` to enable resources, run any platform-specific init callback, sanitize capabilities, tune the timer, and program per-port DMA transaction sizes. Only after that does it call `ahci_platform_init_host()`.

Suspend uses `ahci_platform_suspend_host()` and then fully clears platform state and resources via `ahci_dwc_clear_host()`. Resume re-enables resources with `ahci_dwc_reinit_host()`, reapplies cached timer and DMACR register values, optionally runs a platform reinit hook, and then resumes the host through `ahci_platform_resume_host()`.

## Dependencies
- Generic AHCI platform framework.
- Device-tree child-port parsing for transaction-size tuning.
- Linux clock framework for `aclk`.
- Common AHCI register abstractions through `ahci.h`.

## Integration Points
- Relies on `device_get_match_data()` to retrieve `struct ahci_dwc_plat_data`; the default in this file only sets `AHCI_PLATFORM_GET_RESETS`.
- Uses `struct ahci_host_priv` `plat_data` to store the DWC-private extension.
- The driver-specific `.host_stop` hook ensures cleanup uses the DWC clear path instead of only generic resource disable.

## Risks
- Capability sanitization rewrites the generic saved capability view; if the DWC registers are misread, higher layers can lose or falsely gain features.
- Port child-node `reg` values drive direct per-port MMIO writes; incorrect DT indexing could corrupt the wrong port registers.
- Resume depends on cached `timv` and `dmacr[]` values remaining valid across power loss and reset domains.

## Test/Build Signals
- Registration signals are `module_platform_driver(ahci_dwc_driver)` and `ahci_dwc_of_match[]`.
- PM is explicit through `DEFINE_SIMPLE_DEV_PM_OPS(ahci_dwc_pm_ops, ...)`.
- Runtime signals include correct warning output from `ahci_dwc_check_cap()`, valid timer recalibration when `aclk` differs, and stable restore of `DMACR` settings after suspend/resume.
