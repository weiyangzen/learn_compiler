# Research: sources/linux/drivers/hwtracing/coresight/ultrasoc-smb.h

## Purpose
This header defines UltraSoc SMB register offsets, register field defaults, resource indices, and driver data structures used by the SMB CoreSight sink implementation.

## Important APIs/Data Structures
Important constants include global register offsets, logical buffer register offsets, default configuration values such as `SMB_GLB_CFG_DEFAULT`, `SMB_LB_CFG_LO_DEFAULT`, interrupt control/status fields, purge bit, and resource indices `SMB_REG_ADDR_RES` and `SMB_BUF_ADDR_RES`. `struct smb_data_buffer` tracks mapped buffer base, hardware base, size, available data size, and read pointer. `struct smb_drv_data` stores MMIO base, CoreSight device, SMB buffer state, miscdevice, spinlock, reader flag, and perf owner PID.

## Control Flow
The header has no executable control flow. `ultrasoc-smb.c` uses the constants during probe hardware initialization, buffer mapping, enable/disable, reset, and data-size computation, and uses the structures as shared state for file operations and CoreSight sink callbacks.

## Dependencies
It depends on Linux bitfield helpers, miscdevice definitions, and spinlock types. The including C file supplies platform, ACPI, CoreSight, and file-operation behavior.

## Integration Points
The structures are the contract between SMB file operations, CoreSight sink operations, hardware initialization, and perf update paths. Register defaults define how the logical buffer operates in continuous circular mode and which status events are visible.

## Risks
The SMB buffer hardware base is stored as a 32-bit value derived from resource start, so platforms with higher address requirements would need careful review. Incorrect default register fields could change flow control, interrupt/event visibility, or continuous-buffer behavior. The state structure combines sysfs reader and perf ownership data, so all users must hold the raw spinlock consistently.

## Test/Build Signals
Build signals include successful compilation of `ultrasoc-smb.c` against this header. Runtime signals include expected default register writes during probe, correct buffer size reporting, read/write pointer tracking, and stable lock-protected transitions between disabled, sysfs, perf, and reading states.
