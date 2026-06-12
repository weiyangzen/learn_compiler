# Research: sources/linux/include/xen/arm/hypervisor.h

## Purpose
This header declares ARM Xen hypervisor global state and early initialization hooks.

## Important APIs/Data Structures
When Xen support is enabled, it declares `HYPERVISOR_shared_info`, `xen_start_info`, and `xen_early_init`. Without `CONFIG_XEN`, `xen_early_init` is a no-op inline. It also provides no-op `xen_arch_register_cpu` and `xen_arch_unregister_cpu` hooks.

## Control Flow
ARM boot code calls `xen_early_init` early to discover and set up Xen shared state. CPU hotplug or registration paths may call the architecture hooks, but in this header they intentionally do nothing.

## Dependencies
The enabled path depends on Xen shared/start info structures from included Xen interfaces in the broader build. The header itself is minimal and conditional on `CONFIG_XEN`.

## Integration Points
It integrates early ARM boot code with Xen shared-info mapping and gives generic Xen code architecture-specific CPU registration hooks.

## Risks
Callers must handle the no-op behavior when Xen support is absent. Global pointers must be initialized before use by event, time, or grant code. The CPU hooks being empty means any needed ARM CPU-specific Xen setup must be elsewhere.

## Test/Build Signals
Build signals include successful compilation for `CONFIG_XEN=y` and `CONFIG_XEN=n`. Runtime signals include non-NULL shared-info/start-info state after early Xen boot and no regressions in CPU register/unregister paths.
