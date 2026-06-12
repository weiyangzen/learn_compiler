# Research: sources/linux/arch/powerpc/platforms/pseries/pmem.c

## Purpose
This file handles hot-add and hot-remove of persistent-memory DRCs on pseries. It bridges pseries hotplug error logs into OF node attach/detach operations so the generic OF platform-device path can create or destroy `ibm,pmemory` devices.

## Important APIs/Data Structures
- `pmem_drc_add_node()` and `pmem_drc_remove_node()`: DRC-oriented hotplug helpers.
- `dlpar_hp_pmem()`: exported hotplug dispatcher that interprets `struct pseries_hp_errorlog`.
- `pmem_node`: cached OF node for the `ibm,persistent-memory` container.
- `drc_pmem_match[]`: match table used by `of_platform_bus_probe()`.

## Control Flow
At boot, `pseries_pmem_init()` checks CPU generation, finds the `ibm,persistent-memory` OF node, and probes child `ibm,pmemory` platform devices through the generic OF bus code. During hotplug, `dlpar_hp_pmem()` refreshes `pmem_node` if needed, validates the error-log type, takes the global device-hotplug lock, and dispatches add/remove. Add acquires the DRC, calls `dlpar_configure_connector()`, and attaches the resulting node under the persistent-memory container. Remove finds the child by `ibm,my-drc-index`, detaches the node, and then releases the DRC, rolling back attach on release failure.

## Dependencies
This file depends on the pseries DLPAR helpers declared in `pseries.h`, OF platform probing, device-hotplug serialization, and the higher-level hotplug event queue in the RAS code.

## Integration Points
Its boot path feeds the platform bus so `papr_scm.c` can bind actual persistent-memory devices. Its runtime path is triggered from hotplug RAS events via `dlpar_hp_pmem()`.

## Risks
Attach/remove correctness depends on DRC state transitions staying aligned with OF node changes; failure in one half can leave cleanup or rollback work. The remove path linearly scans child nodes by `ibm,my-drc-index`, which is simple but not optimized. Comments note that the OF reconfig notifier and generic OF population do important side work outside this file.

## Test/Build Signals
Registration is via `machine_arch_initcall(pseries, pseries_pmem_init)`. Runtime visibility comes from `pr_info()` / `pr_err()` logs for add/remove outcomes. Validation requires pmem DLPAR events or boot-time discovery of `ibm,persistent-memory` nodes on POWER8+ pseries systems.
