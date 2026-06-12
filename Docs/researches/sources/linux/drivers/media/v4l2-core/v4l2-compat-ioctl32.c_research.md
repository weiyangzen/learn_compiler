# Research: sources/linux/drivers/media/v4l2-core/v4l2-compat-ioctl32.c

## Purpose

This file implements the V4L2 compat-ioctl bridge used when a 32-bit userspace process calls V4L2 ioctls on a 64-bit kernel. It translates selected 32-bit ABI structures to the native kernel ABI, invokes the normal V4L2 ioctl path, then translates results back to the 32-bit layout. It is intentionally narrow: only ioctls whose argument layout differs because of pointer size, alignment, or old 32-bit time types have custom conversion.

## Important APIs/Data Structures

- `v4l2_compat_ioctl32()` is the exported compat entry point used by `v4l2_fops.compat_ioctl` in `v4l2-dev.c`.
- `v4l2_compat_translate_cmd()` maps compat command numbers such as `VIDIOC_G_FMT32`, `VIDIOC_QBUF32`, and optional `*_TIME32` commands to native `VIDIOC_*` command numbers.
- `v4l2_compat_get_user()` and `v4l2_compat_put_user()` convert top-level ioctl argument structures before and after native dispatch.
- `v4l2_compat_get_array_args()` and `v4l2_compat_put_array_args()` convert nested arrays such as multiplanar `struct v4l2_plane[]` and `struct v4l2_ext_control[]`.
- Compat wrapper structs include `v4l2_window32`, `v4l2_format32`, `v4l2_create_buffers32`, `v4l2_buffer32`, `v4l2_buffer32_time32`, `v4l2_plane32`, `v4l2_ext_controls32`, `v4l2_ext_control32`, `v4l2_event32`, `v4l2_event32_time32`, and `v4l2_edid32`.
- `ctrl_is_pointer()` detects pointer-valued controls through an active `v4l2_ctrl_handler` or the driver's `vidioc_query_ext_ctrl` implementation so extended-control payload pointers are preserved correctly.

## Control Flow

`v4l2_compat_ioctl32()` first rejects devices without an unlocked ioctl path or without active registration. V4L2 public ioctls are passed to the normal unlocked ioctl with `compat_ptr(arg)` after the command is accepted by `_IOC_TYPE(cmd) == 'V'` and `_IOC_NR(cmd) < BASE_VIDIOC_PRIVATE`; private ioctls are delegated to the driver's `compat_ioctl32` hook if present.

The actual data conversion is split by ioctl stage. `v4l2_compat_get_user()` copies 32-bit top-level arguments into native structs using per-structure helpers. `v4l2_compat_get_array_args()` handles secondary user pointers after the top-level struct is known: for multiplanar buffers it converts plane arrays using the buffer memory type, and for extended controls it preserves payload pointers for pointer controls. After native ioctl execution, `v4l2_compat_put_array_args()` and `v4l2_compat_put_user()` copy converted results back to the 32-bit structures.

Format and buffer conversion are type-sensitive. `get_v4l2_format32()` switches on `V4L2_BUF_TYPE_*` to copy only the active union member. Buffer and plane conversion switch on `V4L2_MEMORY_*` to interpret the shared `m` union as an offset, user pointer, dma-buf fd, or planes pointer.

## Dependencies

The file depends on Linux compat helpers (`compat_ptr`, `compat_caddr_t`, `copy_from_user`, `copy_to_user`, `get_user`, `put_user`), V4L2 UAPI definitions from `linux/videodev2.h`, and core V4L2 types from `media/v4l2-dev.h`, `media/v4l2-fh.h`, `media/v4l2-ctrls.h`, and `media/v4l2-ioctl.h`. It is conditionally compiled around `CONFIG_COMPAT`, `CONFIG_COMPAT_32BIT_TIME`, and `CONFIG_X86_64` ABI differences.

## Integration Points

- `v4l2-dev.c` installs `v4l2_compat_ioctl32` as the compat file operation when `CONFIG_COMPAT` is enabled.
- The normal native ioctl dispatcher consumes the converted native structures and calls driver `v4l2_ioctl_ops`.
- Control conversion integrates with `v4l2_ctrl_find()` and `vidioc_query_ext_ctrl` to identify payload controls.
- Request API fields such as `request_fd` are preserved in buffer and extended-control compat structures, allowing 32-bit request-aware applications to use the same native paths.

## Risks

The main risk is ABI drift: any change to a V4L2 userspace structure containing pointers, alignment-sensitive timestamps, or nested payloads must be mirrored here or 32-bit userspace can silently miscommunicate with 64-bit kernels. Pointer controls are especially sensitive because copying the entire compat control back could overwrite the original 32-bit payload pointer. Multiplanar conversion relies on `length` and `memory` supplied by userspace and native validation later in the ioctl path, so incorrect conversion can cause bad pointer interpretation. Time32 support and the x86_64 event layout are compile-time ABI forks that need targeted testing.

## Test/Build Signals

Build coverage comes from compiling V4L2 core with `CONFIG_COMPAT`, with additional paths enabled by `CONFIG_COMPAT_32BIT_TIME` and `CONFIG_X86_64`. Runtime signals include successful 32-bit `v4l2-compliance` runs on a 64-bit kernel for `VIDIOC_G/S/TRY_FMT`, buffer queue/dequeue, event dequeue, EDID, and extended controls, including pointer payload controls and multiplanar queues. Fault-injection or negative tests should exercise `-EFAULT`, `-EINVAL`, and `-ENODEV` paths for invalid user pointers, invalid buffer types, unknown private ioctls, and unregistered devices.
