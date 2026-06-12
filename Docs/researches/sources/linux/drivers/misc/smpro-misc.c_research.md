# Research: sources/linux/drivers/misc/smpro-misc.c

## Purpose
`smpro-misc.c` exposes miscellaneous Ampere Altra SMpro functions through sysfs: boot progress reporting and SoC power limit read/write.

## Important APIs/Data Structures
`struct smpro_misc` stores the parent regmap. The driver defines `boot_progress` as read-only and `soc_power_limit` as read/write attributes in `smpro_misc_groups`. Register constants cover boot-stage/progress registers and `SOC_POWER_LIMIT`.

## Control Flow
Probe allocates private data and obtains the parent regmap. `boot_progress_show()` reads current stage, boot stage, low/high progress words, optionally writes a firmware-acknowledgement bit when the reported stage is older than the current stage, swabs progress words, and emits a packed hex byte string. `soc_power_limit_show()` reads one register and emits decimal. `soc_power_limit_store()` parses an unsigned integer and writes it to the power-limit register.

## Dependencies
The file depends on platform-device probing, parent regmap access, sysfs device groups, and basic conversion helpers such as `kstrtoul()`. It assumes the parent SMpro device exposes the register map.

## Integration Points
As an SMpro child driver, it integrates entirely through the parent regmap. Its sysfs files are the user/kernel boundary for boot progress and power limit control. The boot-progress path coordinates with firmware by writing back to `BOOTSTAGE` when a stage has been consumed.

## Risks
`boot_progress_show()` returns `-EINVAL` if firmware reports a boot stage greater than current stage, which may expose transient firmware ordering issues. `soc_power_limit_store()` accepts any unsigned long that fits the parser and casts it to register width without local range checking. Failed `regmap_write()` in store is normalized to `-EPROTO`, losing the original regmap error.

## Test/Build Signals
Build requires platform and regmap support. Runtime checks should confirm parent regmap discovery, presence of the two sysfs files, stable packed boot-progress output across stage transitions, correct acknowledgement writes, and power-limit write/readback behavior on hardware or a regmap test double.
