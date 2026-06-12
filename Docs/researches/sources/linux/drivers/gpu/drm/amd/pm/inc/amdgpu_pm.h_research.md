# Research: sources/linux/drivers/gpu/drm/amd/pm/inc/amdgpu_pm.h

## Purpose

`amdgpu_pm.h` defines the common PM sysfs/debugfs interface scaffolding used by `amdgpu_pm.c` and callers that initialize or tear down PM user interfaces. It gives names, IDs, flags, update hooks, and construction macros for AMDGPU PM device attributes.

## Important APIs And Data Structures

`struct cg_flag_name` maps a clock-gating flag to display text for debug output.

`enum amdgpu_device_attr_flags` currently defines `ATTR_FLAG_BASIC` and `ATTR_FLAG_ONEVF`, with masks for type and mode bits. These flags are used to decide which PM sysfs files should be exposed in bare-metal, one-VF, or other SR-IOV modes.

`enum amdgpu_device_attr_states` describes whether an attribute is supported after update-hook evaluation.

`enum amdgpu_device_attr_id` assigns stable IDs to PM sysfs files such as `power_dpm_state`, `power_dpm_force_performance_level`, `pp_num_states`, DPM clock nodes, overdrive nodes, busy sensors, `pcie_bw`, `pp_features`, `unique_id`, thermal logging, APU thermal cap, metrics, SmartShift nodes, and `pm_metrics`. `device_attr_id__count` terminates the set.

`struct amdgpu_device_attr` wraps a Linux `struct device_attribute` with an AMDGPU PM attribute ID, flags, and an optional `attr_update` callback. `struct amdgpu_device_attr_entry` links created attributes into a cleanup list.

The helper macros `to_amdgpu_device_attr`, `__AMDGPU_DEVICE_ATTR`, `AMDGPU_DEVICE_ATTR`, `AMDGPU_DEVICE_ATTR_RW`, and `AMDGPU_DEVICE_ATTR_RO` generate table entries with consistent show/store naming conventions such as `amdgpu_get_<name>` and `amdgpu_set_<name>`.

Public functions declared here are `amdgpu_pm_sysfs_init`, `amdgpu_pm_virt_sysfs_init`, `amdgpu_pm_sysfs_fini`, `amdgpu_pm_virt_sysfs_fini`, and `amdgpu_debugfs_pm_init`.

## Control Flow

This header has no runtime control flow. It defines the static metadata model used by implementation code. The expected flow is: build an array of `struct amdgpu_device_attr` with the macros, run an update callback to mark support and adjust permissions, create supported Linux device files, record them as `amdgpu_device_attr_entry` nodes, and remove them during PM teardown.

## Dependencies

The header depends on Linux device attributes, list heads, permissions macros, and `container_of`. It references `struct amdgpu_device` in callback and lifecycle function prototypes and uses `uint32_t` for update masks.

It is tightly coupled to the handler naming convention in `amdgpu_pm.c`: macros assume matching `amdgpu_get_*` and optionally `amdgpu_set_*` functions exist for each attribute name.

## Integration Points

`amdgpu_pm.c` consumes the enums, structures, and macros to define `amdgpu_device_attrs[]`, apply visibility policy, and register device files. Device lifecycle code calls the declared sysfs init/fini functions, while AMDGPU debugfs setup calls `amdgpu_debugfs_pm_init`.

The virtual PM sysfs declarations provide a separate hook for virtualization-specific PM files, even though their implementation is not in this source file.

## Risks

Attribute IDs must stay synchronized with macro-generated names and any logic that compares `attr_id`, such as `DEVICE_ATTR_IS` checks in `amdgpu_pm.c`. Adding a new sysfs file without updating the enum, handlers, flags, and support logic can produce missing symbols or incorrectly exposed nodes.

The macro convention is concise but unforgiving. A typo in the attribute name changes both the enum token and function names expected by the compiler. Permission modes are embedded at declaration time and later mutated by update hooks, so shared static attribute objects must not be reused in ways that leak permission changes across devices unexpectedly.

## Test And Build Signals

Build signals include missing `amdgpu_get_*` or `amdgpu_set_*` handlers, enum-name mismatches, bad callback signatures, and missing Linux type definitions. Runtime signals are correct sysfs file presence and permissions across bare-metal, one-VF, multi-VF, unsupported-ASIC, and DPM-disabled cases, plus clean removal during driver teardown.
