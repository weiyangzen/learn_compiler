# Research: sources/linux/drivers/hwtracing/coresight/ultrasoc-smb.c

## Purpose
This file implements the UltraSoc/Siemens System Memory Buffer (SMB) as a CoreSight sink with both sysfs-style miscdevice reading and perf AUX integration. It configures SMB hardware, maps the backing buffer, tracks circular-buffer read/write positions, and exposes management registers.

## Important APIs/Data Structures
The driver state is `struct smb_drv_data` and `struct smb_data_buffer` from `ultrasoc-smb.h`. File operations are `smb_open()`, `smb_read()`, and `smb_release()`. CoreSight sink operations are `smb_enable()`, `smb_disable()`, `smb_alloc_buffer()`, `smb_free_buffer()`, and `smb_update_buffer()`. Buffer helpers include `smb_update_data_size()`, `smb_update_read_ptr()`, `smb_reset_buffer()`, and `smb_sync_perf_buffer()`.

## Control Flow
Probe maps SMB control registers, initializes hardware defaults, maps the buffer resource with write-back memory attributes, enables the upstream UltraSoc path via ACPI DSM, resets the logical buffer, and registers both a CoreSight sink and a miscdevice. Sysfs mode enables hardware if the sink is disabled. Perf mode validates a perf buffer, enforces a single PID owner, enables hardware, and records `CS_MODE_PERF`. Disable requires no active reader, decrements refcount, disables hardware on the last user, clears PID, and returns the device to disabled mode. Perf update disables hardware, computes available data, drops old data if larger than perf space, copies circular SMB data into perf pages, and flags truncation when appropriate.

## Dependencies
The file depends on ACPI DSM calls, platform device resources, CoreSight sink registration, CoreSight ETM perf buffer structures, miscdevice file operations, circular buffer macros, raw spinlocks, MMIO access, and register constants from `ultrasoc-smb.h`.

## Integration Points
SMB registers as `CORESIGHT_DEV_SUBTYPE_SINK_BUFFER` and also exposes `/dev/<name>` through miscdevice for direct reads. A `mgmt` sysfs group exposes read position, write position, buffer status, and buffer size. ACPI ID `HISI03A1` binds the platform driver, and a vendor DSM toggles hardware on the tracing path.

## Risks
SMB has two consumption paths, so `reading`, CoreSight mode, refcount, and PID checks are critical to avoid reading while tracing or mixing perf sessions. The buffer hardware write pointer is read-only, so reset synchronizes the software read pointer to hardware state after purge. Perf update disables hardware and drains all available data; if the SMB buffer exceeds perf AUX space, old data is discarded and truncation is signaled. ACPI DSM failure prevents probe and disables integration.

## Test/Build Signals
Build signals include ACPI, CoreSight, miscdevice, and platform driver support. Runtime signals include successful `ultra_smb*` CoreSight registration, miscdevice creation, valid `mgmt` attributes, successful ACPI DSM enable/disable, direct read behavior that advances the read pointer, and perf AUX truncation flags when SMB data exceeds available space.
