# Research: sources/linux/drivers/gpu/drm/amd/pm/amdgpu_pm.c

## Purpose

`amdgpu_pm.c` implements AMDGPU's user-visible power-management interfaces. It exposes DPM and PowerPlay controls through device sysfs files, hwmon sensor files, optional board and PM policy sysfs groups, overdrive fan-control kobjects, and debugfs PM diagnostics. The file does not implement ASIC-specific SMU policy itself; instead, it validates user input, gates access around reset/suspend/runtime-PM state, and delegates hardware operations to the `amdgpu_dpm_*` API surface.

## Important APIs And Data Structures

Externally visible entry points are `amdgpu_pm_sysfs_init`, `amdgpu_pm_sysfs_fini`, and `amdgpu_debugfs_pm_init`. `amdgpu_pm_sysfs_init` registers hwmon groups, per-device PM attributes, overdrive `gpu_od` kobjects, `pm_policy` groups, and board metrics when the device and SMU report support. `amdgpu_pm_sysfs_fini` tears down overdrive kobjects, hwmon, and tracked device attributes. `amdgpu_debugfs_pm_init` creates `amdgpu_pm_info`, optionally creates `amdgpu_pm_prv_buffer`, and asks DPM to initialize STB debugfs support.

The file's key local structures are `struct od_attribute`, `struct od_kobj`, `struct od_feature_ops`, `struct od_feature_item`, `struct od_feature_container`, and `struct od_feature_set`, which model nested overdrive sysfs files under `gpu_od`. `struct hwmon_temp_label` maps temperature channels to labels, `struct amdgpu_pm_policy_attr` binds PM policy sysfs files to `enum pp_pm_policy`, and `amdgpu_device_attrs[]` is the central table for PM sysfs attributes.

Major sysfs handlers cover legacy power-state selection, forced performance levels, PowerPlay state and table access, DPM clock masks, overdrive clock/voltage commands, PowerPlay feature masks, power profiles, busy sensors, PCIe bandwidth, unique ID, thermal throttling logging, APU thermal cap, GPU/PM metrics blobs, SmartShift reporting and bias, board metrics, and PM policy selection.

The hwmon surface uses `SENSOR_DEVICE_ATTR` entries for temperatures, thermal thresholds, fan PWM/RPM, voltages, power readings and caps, and clock frequencies. Visibility is calculated by `hwmon_attributes_visible` from APU/dGPU status, GC IP version, SR-IOV mode, fan presence, DPM support callbacks, multi-AID status, and sensor availability.

## Control Flow

Most read handlers call `amdgpu_pm_get_access_if_active`, collect one value or blob through an `amdgpu_dpm_*` function, then call `amdgpu_pm_put_access`. Writes generally parse and validate sysfs text first, call `amdgpu_pm_get_access`, delegate to the matching DPM operation, and return either the original byte count or an errno. The access helpers reject reset, incomplete init, and suspend states; the active-only helper also refuses runtime-suspended devices unless runtime PM is unavailable.

Attribute creation flows through `amdgpu_device_attr_create_groups`. For each entry in `amdgpu_device_attrs[]`, `amdgpu_device_attr_create` calls an attribute-specific update hook or `default_attr_update`, skips unsupported entries, creates the device file, and records it in `adev->pm.pm_attr_list` for cleanup. Update hooks adjust support and sometimes clear write bits for SR-IOV, unsupported IP versions, missing display hardware, multi-AID devices, or unavailable SMU callbacks.

`amdgpu_pm_sysfs_init` first avoids duplicate initialization and exits early when DPM is disabled. It registers hwmon unless the VF mode is multi-VF, chooses an attribute mask from SR-IOV mode, creates PM sysfs files, initializes overdrive kobjects when overdrive is supported, adds the `pm_policy` group when policy info is supported, and adds board metrics when temperature and sensor hooks are available. Error paths remove previously created files and unregister hwmon.

Overdrive fan controls use `amdgpu_od_set_init`. It creates a top-level `gpu_od` kobject, decides whether a feature container should be a directory or direct file, creates visible subfeatures, and removes the whole tree if no real feature was exposed. Store paths parse commands such as commit/reset or numeric parameter lists and call `amdgpu_dpm_odn_edit_dpm_table`, followed by `AMD_PP_TASK_READJUST_POWER_STATE` for commit.

Debugfs flow is read-driven. `amdgpu_debugfs_pm_info_show` obtains PM access, lets DPM print the current performance level when available, otherwise prints clocks, voltages, power, temperature, load, SMC feature mask, and media-engine state from sensors. It then prints clock-gating state from `amdgpu_device_ip_get_clockgating_state`. The private-buffer debugfs file reads a PMFW memory buffer returned by `amdgpu_dpm_get_smu_prv_buf_details`.

## Dependencies

The file includes AMDGPU core headers (`amdgpu.h`, `amdgpu_drv.h`, `amdgpu_pm.h`, `amdgpu_dpm.h`, `atom.h`) and Linux PCI, hwmon, sysfs, runtime PM, string-choice, nospec, and processor headers. It depends heavily on DPM/SMU functions declared in `amdgpu_dpm.h`, on `amdgpu_pm.h` attribute definitions, on DRM device conversion helpers, and on `adev` fields such as `pm`, `flags`, `family`, `virt`, `vcn`, `throttling_logging_rs`, and `unique_id`.

Important external integration names visible in this file include `amdgpu_ip_version`, `amdgpu_sriov_*`, `amdgpu_virt_get_sriov_vf_mode`, `amdgpu_device_supports_smart_shift`, `amdgpu_device_has_display_hardware`, `amdgpu_is_multi_aid`, `amdgpu_asic_get_pcie_usage`, `pcie_get_mps`, `mgpu_info`, `amdgpu_device_ip_get_clockgating_state`, and Linux `hwmon_device_register_with_groups`, `device_create_file`, `devm_device_add_group`, `sysfs_create_file`, and `debugfs_create_file`.

## Integration Points

The device lifecycle calls into this file after hardware PM support is initialized and before teardown. Sysfs users interact through `/sys/bus/pci/devices/...` PM files, `hwmon` sensor files, optional `board/` and `pm_policy/` groups, and `gpu_od/` overdrive controls. Debuggers and diagnostics use debugfs entries under the DRM minor root.

The file is also a compatibility layer between old PowerPlay sysfs names and modern SMU/DPM implementations. Almost every handler delegates to `amdgpu_dpm_*`, so ASIC-specific behavior lives behind callbacks while this file owns common parsing, permission, visibility, runtime-PM, and sysfs lifetime rules.

SR-IOV is a major integration point. One-VF mode exposes a reduced but writable subset; multi-VF mode suppresses hwmon and most PM attributes; several update hooks remove store methods or hide nodes for specific VF/IP-version combinations.

## Risks

Runtime access ordering is the highest risk. Handlers must pair `amdgpu_pm_get_access*` with `amdgpu_pm_put_access`; missing a put can pin runtime PM, while accessing hardware without the guard can race reset, suspend, or incomplete initialization.

Input parsers are intentionally small and bounded. Overdrive and power-profile parsers use fixed 128-byte buffers and 64-value parameter arrays; changes must preserve length checks, delimiter handling, and errno behavior. `amdgpu_read_mask` restricts clock masks to 32 levels and uses a bounded copy.

Visibility logic is hardware-specific and easy to regress. A node exposed on an unsupported ASIC may return confusing errors or allow invalid SMU commands; a hidden node can break userspace monitoring tools. SR-IOV write-bit adjustments are especially sensitive because VFs may be allowed to read but not control PM state.

Cleanup must mirror creation. Device attributes are tracked in `pm_attr_list`, but devm-managed groups and manually added files have different lifetimes. Overdrive kobjects own dynamically allocated attributes and must remove files before `kobject_put`.

Several handlers return binary metric blobs through sysfs and truncate or reject sizes near `PAGE_SIZE`. Any change to metric buffer handling must preserve the sysfs page-size contract and avoid copying from null or unsupported DPM results.

## Test And Build Signals

Build signals include `CONFIG_DEBUG_FS` enabled and disabled, hwmon API availability, and callback signature drift in `amdgpu_dpm.h` or `amdgpu_pm.h`. Compiler warnings around enum conversions, format strings for `u64`/`ssize_t`, and missing prototypes are useful early indicators.

Runtime smoke tests should verify `amdgpu_pm_sysfs_init` creates expected files when DPM is enabled, creates none when DPM is disabled, and unwinds cleanly on simulated creation errors. Reads should cover `power_dpm_force_performance_level`, DPM clock nodes, `gpu_busy_percent`, `gpu_metrics`, hwmon temperature/power/fan files, PM policy files, and debugfs `amdgpu_pm_info`.

Behavioral tests should cover invalid sysfs writes, runtime-suspended devices, suspend/reset rejection, SR-IOV one-VF versus multi-VF visibility, APUs versus dGPUs, no-fan boards, multi-AID devices, unsupported sensors returning `-EOPNOTSUPP`, overdrive commit/reset flows, and PM sysfs teardown followed by reinitialization.
