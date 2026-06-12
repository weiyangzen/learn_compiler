# Research: sources/linux/include/uapi/linux/fd.h

## Purpose
This header defines the legacy floppy disk ioctl ABI, including media geometry, formatting, drive parameters, controller state, write-error tracking, and raw floppy controller commands.

## Important APIs/Data Structures
Important structs include `floppy_struct`, `format_descr`, `floppy_max_errors`, `floppy_drive_params`, `floppy_drive_struct`, `floppy_fdc_state`, `floppy_write_errors`, and `floppy_raw_cmd`. Ioctls include parameter get/set, formatting begin/track/end, message control, flush, drive type/status, reset, FDC status, write error clear/get, raw command, twaddle, and eject.

## Control Flow
The ABI supports both high-level media configuration and low-level FDC command flow. Userspace can configure geometry, format tracks, poll state, reset hardware, or submit raw command batches with DMA buffers and reply storage.

## Dependencies
It includes `linux/ioctl.h` and `linux/compiler.h` for ioctl encoding and `__user` annotations.

## Integration Points
It integrates with `/dev/fd*`, floppy utilities, format tools, diagnostics, and low-level controller test programs. It also uses register command constants from `fdreg.h` in raw command users.

## Risks
This is an old ABI with embedded userspace and kernel pointers, bitfields, and architecture-sensitive `unsigned long` fields. Raw commands can expose hardware quirks and require careful privilege checks. Structure growth is constrained by compatibility expectations.

## Test/Build Signals
Build checks validate legacy header compatibility. Runtime testing requires floppy hardware or emulation and should cover ioctl encoding, geometry round trips, raw command failure paths, reset behavior, and 32-bit compat layout.
