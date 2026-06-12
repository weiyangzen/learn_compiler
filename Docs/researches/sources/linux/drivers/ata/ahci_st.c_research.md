# Research: sources/linux/drivers/ata/ahci_st.c

## Purpose
`ahci_st.c` is the STMicroelectronics AHCI platform driver. It acquires optional reset domains, programs vendor-specific OOB timing, and makes power-reset assertion part of host stop and suspend behavior.

## Important APIs/Data Structures
- `struct st_ahci_drv_data`: stores reset controls `pwr`, `sw_rst`, and `pwr_rst`.
- `st_ahci_configure_oob()`: writes timing values into the vendor-specific OOB register using the documented write-enable sequence.
- `st_ahci_deassert_resets()`: deasserts all discovered reset lines in a defined order.
- `st_ahci_probe_resets()`: looks up reset lines by name and tolerates missing optional resets.
- `st_ahci_host_stop()`: asserts power-down reset before disabling generic resources.

## Control Flow
Probe allocates `st_ahci_drv_data`, gets generic AHCI resources, stores the private state in `hpriv`, acquires and deasserts available resets, enables generic resources, programs the OOB register, and activates the host with a custom `.host_stop` override.

Suspend first uses `ahci_platform_suspend_host()`, then asserts the power-down reset if present, and finally disables generic resources. Resume reenables generic resources, deasserts resets again, reapplies the OOB timing configuration, and then calls `ahci_platform_resume_host()`.

## Dependencies
- Generic AHCI platform framework.
- Linux reset-controller API and MMIO accessors.
- Generic AHCI ops through `ahci_platform_ops`.

## Integration Points
- Uses `hpriv->plat_data` only for reset storage; generic AHCI data path remains unchanged.
- The OOB programming is an ST-specific init/resume step layered ahead of generic host resume.
- Missing reset lines are treated as normal, which keeps the driver usable across board variants with incomplete reset wiring.

## Risks
- Reset naming is board-contract-sensitive; renamed DT reset lines would quietly degrade to missing optional resets.
- The OOB write-enable sequence is device-specific and order-dependent.
- Host-stop and suspend both assert power-down, so future changes to generic resource teardown must preserve that ordering.

## Test/Build Signals
- Registration signals are `module_platform_driver(st_ahci_driver)` and the `st,ahci` OF match table.
- PM is explicit through `DEFINE_SIMPLE_DEV_PM_OPS(st_ahci_pm_ops, ...)`.
- Runtime success signals include correct reset acquisition/deassertion and stable resume after OOB reprogramming.
