# Research: sources/linux/drivers/platform/mellanox/mlxbf-bootctl.c

## Purpose
`mlxbf-bootctl.c` implements the Mellanox/NVIDIA BlueField boot-control platform driver. It exposes reset-time boot actions, watchdog-after-reset state, secure-boot fuse state, manufacturing EEPROM fields, RShim boot FIFO data, RShim log injection, ICM carveout size, OS-up signaling, firmware reset, and RTC low-battery state through sysfs while delegating privileged operations to the Arm trusted firmware SiP service.

## Important APIs and Data Structures
- The driver registers a `platform_driver` named `mlxbf-bootctl` with ACPI ID `MLNXBF04` and `dev_groups = mlxbf_bootctl_groups`.
- `mlxbf_bootctl_smc()` is the central wrapper around `arm_smccc_smc()` for simple two-argument boot-control calls.
- `struct mlxbf_bootctl_name` and `boot_names[]` map sysfs reset action strings (`external`, `emmc`, `swap_emmc`, `emmc_legacy`, `none`) to SMC action values.
- Sysfs attributes include `post_reset_wdog`, `reset_action`, `second_reset_action`, `lifecycle_state`, `secure_boot_fuse_state`, `fw_reset`, `rsh_log`, `large_icm`, `os_up`, `oob_mac`, `opn`, `sku`, `modl`, `sn`, `uuid`, `rev`, `mfg_lock`, `rtc_battery`, and a binary `bootfifo` file.
- Global `__iomem` pointers cache mapped RShim boot FIFO count/data registers, RShim semaphore, and scratch-buffer control/data registers.
- Separate mutexes serialize operations that target shared firmware state: ICM, OS-up, manufacturing data, and RTC low-battery access.

## Control Flow
- Probe maps four platform resources: boot FIFO data, boot FIFO count, RShim semaphore, and scratch buffer registers. It then checks the SiP service UUID through `MLXBF_BOOTCTL_SIP_SVC_UID`, restores the default eMMC boot action, and creates the binary `bootfifo` sysfs file.
- Reset-action show/store callbacks call `mlxbf_bootctl_show()` and `mlxbf_bootctl_store()`, converting between strings and SMC action values.
- Fuse-state show paths call `MLXBF_BOOTCTL_GET_TBB_FUSE_STATUS`; lifecycle output decodes secure/test/development bits, while secure-boot state walks the four key slots and reports whether each key is free, in use, incomplete, wasted, skipped, or invalid.
- `rsh_log_store()` parses an optional severity prefix, locks the RShim log semaphore with `readq_poll_timeout()`, writes a packed log header, then streams the message as 64-bit words into the scratch buffer.
- Manufacturing attributes read or write fixed-length 64-bit chunks with `MLXBF_BOOTCTL_GET_MFG_INFO` and `MLXBF_BOOTCTL_SET_MFG_INFO`; `oob_mac` has special colon-separated MAC parsing and formatting.
- `mlxbf_bootctl_bootfifo_read()` polls the count register for up to 500 ms and drains 64-bit words from the boot FIFO into the user buffer.

## Dependencies
- Uses ACPI platform discovery, Arm SMCCC calls, sysfs device attributes, binary sysfs attributes, memory-mapped I/O helpers, polling helpers, Ethernet MAC helpers, and kernel mutexes.
- Depends on command IDs and bounds in `mlxbf-bootctl.h`.
- Runtime behavior depends on BlueField firmware implementing the expected SiP UUID and command set.

## Integration Points
- System management software interacts with the driver through `/sys/devices/.../mlxbf-bootctl` attributes.
- Boot firmware consumes reset action, watchdog, ICM, manufacturing, OS-up, and log messages provided through the SMC and RShim interfaces.
- The binary `bootfifo` file integrates RShim boot log/status data into Linux user space.
- ACPI supplies the MMIO resources and binds the device via `MLNXBF04`.

## Risks
- Firmware command failures are mostly surfaced as `-EPERM`, `-EINVAL`, or raw negative SMC returns; user space must not assume writes succeeded just because input parsing passed.
- Manufacturing data writes are chunked and stop on the first firmware error, so partial programming is possible if firmware accepts some chunks and rejects later chunks.
- `mfg_lock_store()` ignores the SMC return value and returns `count` after input validation, which may hide a firmware lock failure.
- RShim logging truncates silently when the scratch buffer has insufficient remaining slots.
- The mapped RShim pointers are global, so the design assumes a single bound device instance.

## Test and Build Signals
- Build coverage comes from enabling the Mellanox platform driver that compiles `mlxbf-bootctl.o`.
- Probe should log no UUID mismatch and should create all normal sysfs attributes plus `bootfifo`.
- Useful runtime checks include reading reset actions, lifecycle and key states, writing `rsh_log`, reading `bootfifo`, and verifying failed invalid inputs for MAC, ICM size, OS-up, and firmware reset keys.
- Firmware-backed tests require BlueField hardware or a platform model that implements the expected SMCCC service.
