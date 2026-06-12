# Research: sources/linux/drivers/hwtracing/coresight/coresight-funnel.c

## Purpose
Implements the Arm CoreSight funnel link driver. A funnel merges multiple ATB input ports into one output path, supporting both static funnels without programmable registers and dynamic funnels with `FUNNEL_FUNCTL` / `FUNNEL_PRICTL` control.

## Important APIs/data structures
`struct funnel_drvdata` stores MMIO base, optional AT and APB clocks, the registered `coresight_device`, priority value, and a raw spinlock. Core callbacks are `funnel_enable()` and `funnel_disable()` through `coresight_ops_link`. Sysfs exposes `priority` and, for dynamic funnels, `funnel_ctrl`.

## Control flow
Probe allocates a CoreSight name, enables clocks, maps MMIO when a resource exists, gathers platform topology data, and registers a `CORESIGHT_DEV_TYPE_LINK` with merge subtype. Enabling a port increments `in->dest_refcnt`; the first user programs hold time, enables the selected input bit, writes priority, and claims the device. Disabling decrements the same reference count and clears the input bit only on the last user, disclaiming the hardware when no inputs remain.

## Dependencies
Depends on CoreSight framework registration and topology parsing, AMBA and platform driver buses, runtime PM, optional clocks, OF/ACPI matching, and the private CoreSight lock/claim helpers from `coresight-priv.h`.

## Integration points
Registered through `coresight_init_driver()` as both `coresight-dynamic-funnel` AMBA and `coresight-funnel` platform drivers. The link callbacks are invoked by CoreSight path enable/disable operations built from firmware graph data.

## Risks
Reference counting is per input connection; mismatched enable/disable calls can underflow or leave a port enabled. Static funnels have no MMIO base, so their behavior relies entirely on fixed hardware wiring. Runtime PM reads of `funnel_ctrl` assume the parent can be resumed successfully, but the show path does not inspect the return from `pm_runtime_get_sync()`.

## Test/build signals
Builds as the CoreSight funnel driver. Runtime validation is successful probe for OF/ACPI/AMBA devices, visible link sysfs nodes, valid `funnel_ctrl` for dynamic funnels, and working trace paths through multi-source topologies.
