# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu_helper.c

## Purpose

This file implements shared PowerPlay/SMU helper routines used across hardware-manager generations. It covers voltage VID conversion, copied and trimmed PowerPlay tables, register polling, DPM table utilities, voltage lookup helpers, EVV voltage queries, thermal interrupt processing, SMU9 IRQ registration, AtomBIOS data-table access, voltage dependency copying, and display watermark table programming.

## Important APIs/Data Structures

- Voltage conversion helpers: `convert_to_vid` and `convert_to_vddc`.
- Table helpers: `phm_copy_clock_limits_array`, `phm_copy_overdrive_settings_limits_array`, `phm_trim_voltage_table`, SVI2 voltage-table builders, and `smu_get_voltage_dependency_table_ppt_v1`.
- DPM helpers: `phm_reset_single_dpm_table`, `phm_setup_pcie_table_entry`, `phm_get_dpm_level_enable_mask_value`, `phm_find_boot_level`, and `phm_get_lowest_enabled_level`.
- Voltage lookup helpers: `phm_get_voltage_index`, `phm_get_voltage_id`, `phm_find_closest_vddci`, `phm_get_sclk_for_voltage_evv`, and `phm_get_voltage_evv_on_sclk`.
- Register polling helpers: `phm_wait_on_register`, `phm_wait_on_indirect_register`, `phm_wait_for_register_unequal`, and `phm_wait_for_indirect_register_unequal`.
- IRQ glue: `phm_irq_process`, local `smu9_irq_funcs`, and `smu9_register_irq_handlers`.
- Watermark layout uses `struct watermarks` from the header and fills rows from `struct dm_pp_wm_sets_with_clock_ranges_soc15`.

## Control Flow

- Copy helpers allocate kernel memory, convert little-endian PowerPlay table entries to CPU order, and hand ownership back through output pointers.
- Voltage trim creates a temporary `pp_atomctrl_voltage_table`, copies unique voltage values in first-seen order, then replaces the original table.
- SVI2 voltage-table builders copy MVDD, VDDCI, or VDD values from dependency/lookup tables and trim duplicates where appropriate.
- Register waits poll once per microsecond until a masked value equals, or does not equal, the requested value. Indirect waits write the indirect index first, then poll the adjacent data register.
- EVV voltage handling dispatches by chip generation: pre-Tonga uses `atomctrl_get_voltage_evv`, Tonga to pre-Polaris uses SCLK-aware EVV with fallback clamping, and Polaris-plus uses AI EVV and converts units.
- `phm_irq_process` decodes legacy, THM, and ROM SMUIO interrupt client/source ids. Low-to-high thermal events schedule delayed software CTF work; under-temperature and hardware CTF log emergencies; hardware CTF triggers `orderly_poweroff(true)`.
- `smu9_register_irq_handlers` allocates one IRQ source and registers THM high/low transitions plus SMUIO GPIO19 CTF with AMDGPU IRQ handling.
- Watermark programming validates row counts, converts kHz clock ranges to MHz little-endian fields, and fills DMIF and MCIF watermark rows.

## Dependencies

- Kernel dependencies include PCI, reboot/poweroff, allocation, delays, and workqueue scheduling.
- PowerPlay dependencies include `hwmgr.h`, `pp_debug.h`, `ppatomctrl.h`, `ppsmc.h`, and AtomBIOS helpers.
- IRQ source IDs come from THM 9.0, SMUIO 9.0, and legacy VI source headers.
- Register polling uses CGS register access through `hwmgr->device`.
- Watermark and display-manager structures are shared with DC/DM power-management code.

## Integration Points

- Hardware managers call these helpers while parsing PowerPlay tables, constructing DPM state, programming PCIe levels, and waiting for hardware registers to settle.
- Thermal interrupt handling integrates AMDGPU IRQ delivery with PowerPlay delayed work and system shutdown for critical thermal faults.
- `smu_atom_get_data_table` provides a common AtomBIOS data-table lookup path for backend initialization code such as SMU8.
- Watermark programming bridges display-manager clock-range requests into the SMU watermark table layout.

## Risks

- `phm_get_lowest_enabled_level` has no zero-mask guard and will shift until a bit is found. Callers must not pass zero.
- Several table helpers assume destination structures have enough fixed storage for `count` entries. They do not independently validate maximum table capacity.
- `phm_trim_voltage_table` returns `-EINVAL` on allocation failure instead of `-ENOMEM`, which reduces diagnostic precision.
- IRQ registration allocates one source object and registers it for multiple IDs; lifetime ownership is handed to AMDGPU IRQ infrastructure and is not freed locally.
- Hardware CTF interrupt handling powers off the system. Misrouted interrupts or incorrect source IDs have severe consequences.
- Watermark conversion truncates kHz to MHz and stores 16-bit little-endian values, so large or highly precise clock ranges lose information.

## Test/Build Signals

- Build signal: this file must compile with PowerPlay table types, AtomBIOS helpers, IRQ source constants, and watermark structures.
- Table signal: copied arrays should contain CPU-endian values, voltage tables should have duplicate entries removed, and generated enable masks should match enabled DPM levels.
- Register signal: wait helpers should return zero on timely match/non-match and `-1` or `-ETIME` on timeout depending on helper.
- IRQ signal: simulated or real thermal interrupts should schedule delayed SW CTF work for high events and invoke orderly poweroff only for hardware CTF events.
- Watermark signal: valid DMIF/MCIF row counts up to four should populate the expected table rows; counts above four should return `-EINVAL`.
