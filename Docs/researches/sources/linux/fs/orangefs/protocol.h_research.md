# Research: sources/linux/fs/orangefs/protocol.h

## Purpose

This header defines the kernel-facing OrangeFS protocol constants, fixed-size wire structures, handle helpers, ioctl numbers, attribute masks, permission bits, object types, and debug macros used by the OrangeFS filesystem implementation. It is the common contract between VFS-facing kernel code and the OrangeFS userspace client protocol.

## Important APIs/Data Structures

- `struct orangefs_khandle` is a 16-byte object handle, aligned to 8 bytes.
- `struct orangefs_object_kref` combines a handle with an OrangeFS filesystem ID.
- `ORANGEFS_khandle_cmp()`, `ORANGEFS_khandle_to()`, and `ORANGEFS_khandle_from()` compare and marshal handles.
- Error constants such as `ORANGEFS_ERROR_BIT`, `ORANGEFS_NON_ERRNO_ERROR_BIT`, and `ORANGEFS_ECANCEL` define the error encoding decoded by utility code.
- Permission bits such as `ORANGEFS_U_READ`, `ORANGEFS_G_WRITE`, and `ORANGEFS_O_EXECUTE` mirror Unix permissions in OrangeFS form.
- Attribute masks such as `ORANGEFS_ATTR_SYS_UID`, `ORANGEFS_ATTR_SYS_SIZE`, and `ORANGEFS_ATTR_SYS_ALL_NOHINT` select fields in `struct ORANGEFS_sys_attr_s`.
- `struct ORANGEFS_keyval_pair` stores xattr key/value payloads.
- `struct ORANGEFS_sys_attr_s` represents server-provided file, directory, or symlink attributes.
- Device ioctl constants and `struct ORANGEFS_dev_map_desc` define the `/dev/orangefs` control interface shape.

## Control Flow

The header itself has no runtime control flow beyond inline helpers. The handle comparison scans bytes from high index to low index. The handle marshal helpers copy 16 bytes to or from external buffers and zero-fill destination padding. Other files use the defined masks to decide which attributes are valid in an upcall or downcall, and use the error constants to normalize server status returns.

## Dependencies

It includes Linux kernel types, spinlock types, slab support, and ioctl definitions. It includes `orangefs-debug.h` for debug mask definitions and exposes `gossip_debug()` and `gossip_err` wrappers. The declared `ORANGEFS_util_translate_mode()` is implemented by the utility source file.

## Integration Points

All listed OrangeFS source files include this header directly. `orangefs-utils.c` consumes object types, attribute masks, flags, and error encoding. `super.c` uses `ORANGEFS_SUPER_MAGIC`, handle conversion, and name limits. `upcall.h` embeds `orangefs_object_kref`, `ORANGEFS_sys_attr_s`, and xattr constants in operation request structures. `xattr.c` relies on the xattr name/value/list limits and xattr flags.

## Risks

The structures are protocol-sensitive and comments call out 32-bit/64-bit compatibility. Changing field sizes, alignment, enum values, name limits, or xattr buffer lengths can break userspace client compatibility. The handle helpers assume the fixed 16-byte handle size even when the caller passes a larger buffer. Error-code bit assignments must remain consistent with `orangefs_normalize_to_errno()`.

## Test/Build Signals

Build signals are broad because this header is central: any mismatch in constants or structure declarations will break OrangeFS compilation. Runtime compatibility signals include successful device ioctl negotiation, mount protocol version checks, GETATTR/SETATTR field interpretation, xattr operations respecting protocol limits, and proper errno conversion for encoded OrangeFS errors.
