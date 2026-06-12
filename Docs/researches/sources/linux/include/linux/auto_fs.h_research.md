# Research: sources/linux/include/linux/auto_fs.h

## Purpose

`auto_fs.h` is the kernel-side wrapper for autofs filesystem ABI definitions. It brings in basic filesystem and ioctl declarations before including the UAPI autofs header.

## Important APIs and Data Structures

The file defines the `_LINUX_AUTO_FS_H` include guard and includes `<linux/fs.h>`, `<linux/ioctl.h>`, and `<uapi/linux/auto_fs.h>`. The substantive autofs protocol constants and structures are supplied by the UAPI header.

## Control Flow

There is no runtime control flow. The header's only behavior is preprocessor inclusion and include-guard protection.

## Dependencies

Direct dependencies are the VFS declarations in `<linux/fs.h>`, ioctl command support in `<linux/ioctl.h>`, and user-visible autofs definitions in `<uapi/linux/auto_fs.h>`.

## Integration Points

This wrapper integrates autofs kernel code with VFS and ioctl types while exposing the shared autofs ABI. It allows internal kernel files to include `<linux/auto_fs.h>` and receive both kernel helper context and UAPI autofs definitions.

## Risks

The file is simple, but it couples internal autofs includes to the UAPI ABI. Changes in `<uapi/linux/auto_fs.h>` can affect user-space compatibility and kernel build behavior. Include-order issues could also surface if future code depends on `fs.h` or `ioctl.h` being pulled in by this wrapper.

## Test and Build Signals

Build signals include successful autofs and VFS-related compilation using this header. Runtime signals belong to autofs mount, expiry, and ioctl behavior implemented elsewhere. No build or test was run for this report.
