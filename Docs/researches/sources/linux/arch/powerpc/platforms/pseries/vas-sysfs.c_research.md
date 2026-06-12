# Research: sources/linux/arch/powerpc/platforms/pseries/vas-sysfs.c

## Purpose
This file builds the pseries sysfs surface for VAS compression capability accounting. It creates a `vas` misc device plus a `vas0/gzip/...` sysfs hierarchy that exposes default and QoS credit counts and accepts management-driven QoS credit updates.

## Important APIs/Data Structures
- `struct vas_caps_entry`: per-capability kobject wrapper carrying a `struct vas_cop_feat_caps *`.
- `struct vas_sysfs_entry`: custom attribute type with typed show/store callbacks.
- `sysfs_add_vas_caps()`: adds `default_capabilities` or `qos_capabilities` child directories.
- `sysfs_pseries_vas_init()`: top-level setup that registers the misc device and root kobjects.

## Control Flow
When `CONFIG_SYSFS` is enabled, `sysfs_pseries_vas_init()` registers a `vas` misc device, creates `vas0` beneath it, and optionally creates a `gzip` child if the advertised feature bits include gzip capabilities. Later, `sysfs_add_vas_caps()` allocates a `vas_caps_entry`, picks the appropriate kobj type and directory name from the capability descriptor, and adds the kobject beneath `gzip`. Reads return atomic credit counters; the `update_total_credits` store handler parses a new total and calls `vas_reconfig_capabilties()`.

## Dependencies
It depends on the local VAS capability structs and reconfiguration helper declared in `vas.h`, the misc-device core, kobject/sysfs internals, and atomic counters embedded in the capability structures.

## Integration Points
The direct integration point is sysfs under the misc-device hierarchy. The store path also serves as the bridge from user-space/HMC-driven QoS updates into kernel-side VAS window reconfiguration.

## Risks
This file assumes pseries exposes only one VAS instance and hardcodes `vas0`, which matches the current hypervisor model but is an explicit platform assumption. Kobject lifetime is manual through `vas_type_release()`, so future changes must preserve allocation/put symmetry. Credit updates trust user space to provide the value already negotiated with the hypervisor.

## Test/Build Signals
Build behavior splits cleanly on `CONFIG_SYSFS`; the stubbed-out functions become no-ops otherwise. Runtime signals are the created `vas` misc device and the `vas0/gzip/...` hierarchy, plus `pr_info()` on successful QoS-credit updates. Validation requires VAS capability discovery elsewhere in the pseries VAS stack.
