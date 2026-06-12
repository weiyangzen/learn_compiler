# Research: sources/linux/drivers/ptp/ptp_vmw.c

## Purpose
`ptp_vmw.c` exposes VMware's virtual precision clock as a Linux PTP hardware clock. It is an ACPI-backed platform driver for the `VMW0005` virtual device and only initializes when the x86 hypervisor type is VMware.

## Important APIs/Data Structures
- `ptp_clock_info ptp_vmw_clock_info` advertises a read-only PTP clock named `ptp_vmw`.
- `ptp_vmw_pclk_read()` uses `vmware_hypercall3(VMWARE_CMD_PCLK_GETTIME, ...)` to read a 64-bit nanosecond counter split into high and low 32-bit words.
- `ptp_vmw_gettime()` converts the nanosecond value to `timespec64`.
- Global `ptp_vmw_clock` stores the registered PTP clock handle.
- `ptp_vmw_acpi_device_ids` matches ACPI HID `VMW0005`.

## Control Flow
Module init checks `x86_hyper_type != X86_HYPER_VMWARE` and exits early on non-VMware systems. On a matching platform device, probe calls `ptp_clock_register()`, records the ACPI companion, and returns. The PTP core calls `.gettime64`, which performs the VMware hypercall and returns `-EIO` on a nonzero hypercall result. Remove unregisters the PTP clock.

## Dependencies
The driver depends on ACPI/platform device plumbing, the PTP clock core, and x86 VMware hypervisor support from `<asm/hypervisor.h>` and `<asm/vmware.h>`. It has no local dependency on the PWM files in this work item.

## Integration Points
It integrates with the PTP subsystem through `ptp_clock_register()` and with firmware discovery through the ACPI platform driver match table. Userspace observes the registered PTP clock through the standard PTP character device interfaces provided by the PTP core.

## Risks
All adjustment, settime, and enable operations return `-EOPNOTSUPP`, so consumers must treat the clock as read-only. The driver uses globals for the device and clock, which matches the assumption that only one VMware precision clock instance is present. Returning `-1` from module init on non-VMware hosts is intentionally simple but not a specific errno.

## Test/Build Signals
Build coverage comes from compiling this source with its PTP/VMware configuration enabled. Runtime signals are successful ACPI binding to `VMW0005`, successful `ptp_clock_register()`, and `ptp_vmw_gettime()` returning zero through the PTP core. Failure paths log PTP registration errors and surface hypercall read failures as `-EIO`.
