# Research: sources/linux/drivers/hwtracing/coresight/coresight-replicator.c

## Purpose
Implements the Arm CoreSight replicator link driver. A replicator splits one incoming ATB stream to multiple outputs, supporting static wiring and dynamic hardware controlled through ID filter registers.

## Important APIs/data structures
`struct replicator_drvdata` stores MMIO base, optional clocks, registered CoreSight device, a raw spinlock, and `check_idfilter_val` for hardware that loses context. Link callbacks are `replicator_enable()` and `replicator_disable()`. Management sysfs attributes expose `idfilter0` and `idfilter1` for dynamic devices.

## Control flow
Probe enables clocks, maps dynamic MMIO resources, detects the Qualcomm context-loss property, parses platform data, registers a split-link CoreSight device, and resets dynamic filters to disabled (`0xff`). Enabling an output claims the device when both filters are disabled, clears the selected output filter to allow trace, and increments `out->src_refcnt`. Disabling restores the selected filter to `0xff` and disclaims when both outputs are disabled.

## Dependencies
Depends on CoreSight registration, claim/lock helpers, AMBA/platform buses, OF/ACPI IDs, runtime PM, optional clocks, and firmware topology parsing from `coresight-platform.c`.

## Integration points
Registered by `coresight_init_driver()` as both a dynamic AMBA driver and a platform driver. CoreSight path enablement calls its link operations when a path traverses a split node.

## Risks
Only output ports 0 and 1 are handled; other ports trigger warnings and `-EINVAL`. Context-loss recovery assumes zeroed ID filters mean lost context when the quirk is set. Reference counts are per output connection, so unbalanced callers can leave a stream duplicated or disabled unexpectedly.

## Test/build signals
Builds as the CoreSight replicator driver. Runtime signals include successful dynamic/static probe, visible `mgmt/idfilter*` attributes for dynamic devices, reset filters at probe, and working trace fan-out paths.
