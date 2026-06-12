# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu_helper.h

## Purpose

This header declares shared SMU/PowerPlay helper APIs and defines register-field convenience macros. It is the common interface for voltage conversions, table utilities, polling helpers, interrupt processing, AtomBIOS table access, watermark programming, and typed register field reads/writes used by multiple hardware-manager implementations.

## Important APIs/Data Structures

- Forward declarations cover `struct pp_atomctrl_voltage_table`, `struct pp_hwmgr`, `struct phm_ppt_v1_voltage_lookup_table`, `struct Watermarks_t`, and watermark range structures.
- `struct watermark_row_generic_t` and `struct watermarks` define the SMU watermark table layout used by `smu_set_watermarks_for_clocks_ranges`.
- Function declarations expose VID/VDDC conversion, PowerPlay array copying, register wait helpers, power-gating capability queries, voltage-table construction and trimming, DPM table helpers, EVV helpers, IRQ handling, SMU9 IRQ registration, AtomBIOS data-table lookup, and watermark table setup.
- Field macros include `PHM_FIELD_SHIFT`, `PHM_FIELD_MASK`, `PHM_SET_FIELD`, `PHM_GET_FIELD`, direct register field read/write helpers, indirect SMC/DIDT field helpers, VFPF indirect helpers, and wait wrappers for direct and indirect registers.
- `phm_get_sysfs_buf` is an inline helper that adjusts a sysfs output pointer back to the current page base and returns the original offset.

## Control Flow

- The header itself is mostly declarations and macros. Macro control flow expands into read-modify-write register operations and polling helper calls.
- `PHM_WRITE_*_FIELD` macros read a register, replace a named field with `PHM_SET_FIELD`, and write the updated value.
- `PHM_WAIT_*` macros convert register and field names into numeric register indices and masks before calling the C polling helpers.
- `phm_get_sysfs_buf` returns early for null input; otherwise it records `offset_in_page(*buf)` and rewinds the buffer pointer by that offset.

## Dependencies

- The header assumes many types are visible from broader PowerPlay include order, including `phm_ppt_v1_clock_voltage_dependency_table`, `pp_atomctrl_voltage_table`, `amdgpu_device`, `amdgpu_irq_src`, `amdgpu_iv_entry`, and display watermark structs.
- Register-field macros require generated register headers that define `mm*`, `ix*`, `reg__field_MASK`, and `reg__field__SHIFT` names.
- CGS register access functions must be available wherever the field macros are used.

## Integration Points

- SMU7 thermal and SMU8 hardware-manager code use the field macros to access indirect SMC registers.
- PowerPlay table parsing and backend initialization code use the declared voltage and dependency-table helpers.
- AMDGPU IRQ setup uses `phm_irq_process` and `smu9_register_irq_handlers`.
- Display watermarks flow from DC/DM clock range structures into the `struct watermarks` layout declared here.

## Risks

- The macros evaluate some arguments more than once through read-modify-write operations. Callers should pass simple expressions with no side effects.
- Register name token-pasting is compile-time only. A typo in register or field names becomes a build error, while an incorrect but valid name can misprogram hardware.
- The header declares `phm_cf_want_microcode_fan_ctrl`, but this listed implementation file set does not include its definition; link availability depends on other project files.
- Some declarations use typedef names without `struct` prefixes, so include order must provide those typedefs.
- `phm_get_sysfs_buf` mutates the caller's buffer pointer; callers must understand the sysfs page-base convention before using it.

## Test/Build Signals

- Build signal: any translation unit using register macros must include the correct generated register headers before macro expansion.
- Link signal: all declared non-inline helpers must resolve from `smu_helper.c` or other hardware-manager files.
- Runtime signal: field write macros should preserve unrelated register bits, wait macros should honor `hwmgr->usec_timeout`, and sysfs emit paths using `phm_get_sysfs_buf` should produce correctly offset output.
