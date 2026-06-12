# Research: sources/linux/include/linux/soundwire/sdw_amd.h

## Purpose
This header defines AMD-specific SoundWire manager platform data, context structures, power-mode quirks, and probe/teardown entry points.

## Important APIs/data structures
Quirk and platform constants include `AMD_SDW_CLK_STOP_MODE`, `AMD_SDW_POWER_OFF_MODE`, `ACP_SDW0`, `ACP_SDW1`, `AMD_SDW_MAX_MANAGER_COUNT`, and ACP revision IDs. `struct acp_sdw_pdata` carries instance/revision/lock data. `struct amd_sdw_manager` contains the embedded `sdw_bus`, MMIO bases, work items, status array, port counts, frame-shape indices, port offset map, quirks, wake mask, power mode, and DAI runtime array. `sdw_amd_acpi_info`, `sdw_amd_ctx`, and `sdw_amd_res` describe ACPI-discovered links, allocated controller context, and global resources.

## Control flow
Controller or DSP-side code scans ACPI with `amd_sdw_scan_controller()`, passes resources to `sdw_amd_probe()`, optionally calls `sdw_amd_get_slave_info()`, and releases with `sdw_amd_exit()`. Work items in `amd_sdw_manager` handle IRQ and peripheral-status processing outside the header.

## Dependencies
It depends on ACPI, SoundWire core definitions, platform devices, workqueues, MMIO pointers, devices, and mutexes.

## Integration points
The header connects AMD ACP platform drivers with the generic SoundWire bus, ACPI firmware descriptions, ALSA/ASoC DAI runtime state, and shared ACP register locking.

## Risks
The power-mode mask changes suspend/resume semantics: power-off mode requires reset and re-enumeration and cannot support in-band wake. Shared ACP register access must use `acp_sdw_lock`. Link masks and manager counts must match firmware and hardware capabilities.

## Test/build signals
Build signals include AMD SoundWire drivers resolving these structures and functions. Runtime signals include correct ACPI link detection, probe context creation, peripheral discovery, and suspend/resume behavior for the selected power mode.
