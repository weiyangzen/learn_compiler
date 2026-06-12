# Research: sources/linux/drivers/platform/x86/amd/hsmp/hsmp.h

## Purpose
`hsmp.h` defines the private shared contract between AMD HSMP common code, ACPI/platform front ends, and optional hwmon support.

## Important APIs/Data Structures
Important structures are `struct hsmp_mbaddr_info` for mailbox base and offsets, `struct hsmp_socket` for per-socket MMIO, metrics, semaphore, device, and read/write callback state, and `struct hsmp_plat_device` for shared misc device, socket array, protocol version, socket count, and probe flag. It declares common exports such as `hsmp_ioctl`, `hsmp_test`, `hsmp_msg_get_nargs`, and `hsmp_metric_tbl_read`.

## Control Flow
The header has no runtime flow, but it defines the call graph boundary: front ends populate `hsmp_socket`, common code sends messages, and optional hwmon code registers sensors.

## Dependencies
It includes device, hwmon, miscdevice, PCI, semaphore, and sysfs headers, and relies on HSMP message definitions from other included AMD headers.

## Integration Points
The header is the primary integration point for `acpi.c`, `plat.c`, `hsmp.c`, and `hwmon.c`, including the `CONFIG_HWMON` stub for `hsmp_create_sensor`.

## Risks
Changing structure fields affects all HSMP objects. The callback signature must match both MMIO and SMN access implementations. The HWMON stub means callers intentionally ignore sensor registration when HWMON is off.

## Test/Build Signals
Build signals include compiling all HSMP files with HWMON enabled and disabled, confirming no missing prototypes or namespace mismatches.
