# Research: sources/linux/drivers/fpga/altera-pr-ip-core-plat.c

## Purpose
- Provides the platform-driver wrapper for the Altera Partial Reconfiguration IP core.
- Maps the platform MMIO resource and delegates FPGA manager registration to the shared PR core helper.

## Important APIs/Data Structures
- `alt_pr_platform_probe()` is the only runtime entry point and calls `devm_platform_ioremap_resource()` followed by `alt_pr_register()`.
- `alt_pr_of_match` binds `altr,a10-pr-ip` device-tree nodes.
- `alt_pr_platform_driver` registers the platform driver named `alt_a10_pr_ip`.

## Control Flow
- Probe maps resource 0 for register access.
- On successful mapping, the shared `altera-pr-ip-core.c` logic registers the FPGA manager.
- Device-managed allocation/mapping handles cleanup; there is no explicit remove callback.

## Dependencies
- Depends on platform devices, OF matching, MMIO support, and the exported `alt_pr_register()` helper from `altera-pr-ip-core.c`.
- Kconfig requires `ALTERA_PR_IP_CORE`, `OF`, and `HAS_IOMEM`.

## Integration Points
- Bridges device-tree-described PR IP into the generic FPGA manager framework through the shared PR core.
- Keeps bus binding separate from hardware programming logic so other wrappers can reuse `alt_pr_register()`.

## Risks
- A wrong resource index or incompatible register layout will still reach the shared PR manager but fail during operations.
- The file is small, so most behavioral risk is dependency drift with the shared core helper or Kconfig/Makefile wiring.

## Test/Build Signals
- Build requires `CONFIG_ALTERA_PR_IP_CORE_PLAT`.
- Runtime signal is successful probe of `altr,a10-pr-ip` and a registered FPGA manager named after the platform device.
