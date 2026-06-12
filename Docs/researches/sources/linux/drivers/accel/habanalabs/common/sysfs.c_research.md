# Research: sources/linux/drivers/accel/habanalabs/common/sysfs.c

## Purpose
This file defines the common sysfs surface for HabanaLabs devices. It exposes firmware versions, device identity, status, reset counters, power/frequency controls, EEPROM access, and optional inference soft-reset controls.

## Important APIs and Data Structures
- `hl_sysfs_init`, `hl_sysfs_fini`: add and remove device sysfs attribute groups.
- `hl_sysfs_add_dev_clk_attr`, `hl_sysfs_add_dev_vrm_attr`: helper hooks used by ASIC code to populate optional attribute groups.
- Show/store handlers:
  - clock: `clk_max_freq_mhz_show/store`, `clk_cur_freq_mhz_show`
  - versions: `vrm_ver_show`, `uboot_ver_show`, `armcp_*`, `cpucp_*`, `cpld_ver_show`, `fuse_ver_show`, `thermal_ver_show`, `fw_os_ver_show`, `preboot_btl_ver_show`
  - reset/control: `soft_reset_store`, `hard_reset_store`
  - status/identity: `device_type_show`, `pci_addr_show`, `status_show`, `soft_reset_cnt_show`, `hard_reset_cnt_show`, `security_enabled_show`, `module_id_show`, `parent_device_show`
  - power/EEPROM: `max_power_show/store`, `eeprom_read_handler`
- Attribute groups:
  - `hl_dev_attr_group`
  - `hl_dev_clks_attr_group`
  - `hl_dev_vrm_attr_group`
  - `hl_dev_inference_attr_group`

## Control Flow
- `hl_sysfs_init` seeds `hdev->max_power` from `asic_prop.max_power_default`, asks ASIC code to populate optional clock/VRM groups, then calls `device_add_groups` for the main attribute set. If inference soft reset is supported, it adds a second attribute group and rolls back the main groups on failure.
- `hl_sysfs_fini` removes the main groups and conditionally removes the inference group.
- Most show handlers fetch `struct hl_device *` from `dev_get_drvdata`, read cached ASIC properties or firmware-managed values, and format them into the sysfs buffer.
- Clock and max-power writers parse user input, validate device operational state when required, update cached fields in `hdev` or `asic_prop`, and call firmware helper hooks (`hl_fw_set_frequency`, `hl_fw_set_max_power`).
- Reset writers parse the write payload only for numeric validity, log a warning, and invoke `hl_device_reset`, with soft reset gated by `allow_inference_soft_reset`.
- `eeprom_read_handler` allocates a temporary buffer, calls `asic_funcs->get_eeprom_data`, copies the result into the sysfs binary buffer, and returns `max_size`.

## Dependencies
- Includes the common driver header plus PCI and Linux type headers.
- Relies on firmware helpers such as `hl_fw_get_frequency`, `hl_fw_set_frequency`, `hl_fw_get_max_power`, and `hl_fw_set_max_power`.
- Uses `hl_device_operational`, `hl_device_reset`, and ASIC callbacks such as `add_device_attr` and `get_eeprom_data`.
- Uses the Linux device/sysfs API: `DEVICE_ATTR_*`, `device_add_groups`, `device_remove_groups`, and binary attributes.

## Integration Points
- This file is the common device-facing sysfs layer used after device initialization.
- ASIC code participates through `add_device_attr` to decide whether clock and VRM groups are exposed and how they are populated.
- Reset paths feed directly into the driver's central reset machinery.
- EEPROM reads and firmware frequency/power controls bridge userspace sysfs operations to device firmware and board-management data.

## Risks
- `soft_reset_store` and `hard_reset_store` parse a numeric value but do not actually require a specific magic value, so any parseable write triggers the reset path.
- `eeprom_read_handler` returns `max_size` even when `get_eeprom_data` fails, because `rc` is ignored after cleanup; that can report success with undefined buffer contents.
- Several show handlers return raw strings from cached firmware properties with minimal validation, so stale or malformed firmware-provided strings propagate directly to sysfs.
- `status_show` uppercases only the first character for backward compatibility, assuming the status string is non-empty and lowercase-initialized.

## Test/Build Signals
- Build success is visible through registration of the defined attribute groups and handlers.
- Runtime signals include explicit `-ENODEV` or `-EINVAL` returns for offline devices and bad input, plus kernel logs for reset requests and group-registration failures.
- Good validation cases include read/write sysfs smoke tests, failed firmware calls, EEPROM error handling, and checking that inference-only groups appear only when `allow_inference_soft_reset` is set.
