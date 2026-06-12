# Research: sources/linux/drivers/misc/amd-sbi/rmi-core.c

## Purpose
Implements AMD SB-RMI/APML protocol transactions and the userspace miscdevice ioctl interface.

## Important APIs/Data Structures
Internal packed message structs `cpu_msr_indata`, `cpu_msr_indata_ext`, and `cpu_msr_outdata` model CPUID/MCA MSR protocol payloads. `rmi_mailbox_xfer()` is exported within the composite driver for mailbox commands and hwmon. `create_misc_rmi_device()` registers `/dev/sbrmi-<addr>`. `sbrmi_ioctl()` dispatches `SBRMI_IOCTL_MBOX_CMD`, `SBRMI_IOCTL_CPUID_CMD`, `SBRMI_IOCTL_MCAMSR_CMD`, and `SBRMI_IOCTL_REG_XFER_CMD`.

## Control Flow
Mailbox transfers lock `data->lock`, write inbound registers, trigger software interrupt, poll `SBRMI_STATUS` for `SW_ALERT_MASK`, read outbound data and firmware status, clear the alert, and return firmware errors via `fw_ret_code`. CPUID and MCAMSR paths cache SB-RMI revision, choose legacy or extended input formats, poll hardware alert status, bulk-read results, validate byte count and firmware status, then update the user message. ioctl wrappers copy messages from userspace, invoke protocol helpers, and copy results back.

## Dependencies
Depends on regmap, miscdevice, mutex, usercopy, delay polling helpers, `rmi-core.h`, and UAPI structs/constants from `uapi/misc/amd-apml.h`.

## Integration Points
`rmi-i2c.c` creates `struct sbrmi_data` and calls `create_misc_rmi_device()`. `rmi-hwmon.c` calls `rmi_mailbox_xfer()` for power attributes. Userspace integrates through the registered misc node and APML ioctls.

## Risks
Protocol correctness depends on revision-specific payload lengths and status-bit timing. Raw register transfer ioctl exposes direct register access to root-only miscdevice users. Error paths must preserve firmware return codes for `-EPROTOTYPE`. The CPUID error cleanup has an indentation-sensitive assignment that should be reviewed carefully if edited.

## Test/Build Signals
Build must include compat ioctl support and UAPI headers. Runtime tests should mock or exercise mailbox read/write, CPUID unsupported revision, extended revision `0x21`/`0x31`, firmware error propagation, timeout behavior, and miscdevice permissions.
