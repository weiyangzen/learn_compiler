# Research: sources/linux/include/linux/auto_dev-ioctl.h

## Purpose

`auto_dev-ioctl.h` is a kernel include wrapper for autofs device ioctl definitions. It exposes the UAPI autofs device ioctl header through the internal `<linux/...>` include namespace.

## Important APIs and Data Structures

This file defines only the `_LINUX_AUTO_DEV_IOCTL_H` include guard and includes `<uapi/linux/auto_dev-ioctl.h>`. The important ioctl command numbers, request structures, and constants are defined in the UAPI header, not here.

## Control Flow

There is no runtime control flow. The preprocessor guard prevents duplicate inclusion, and the single include forwards all substantive definitions from the UAPI layer.

## Dependencies

The only direct dependency is `<uapi/linux/auto_dev-ioctl.h>`. Any users of this header indirectly depend on the autofs device ioctl ABI remaining compatible with user-space tools.

## Integration Points

This wrapper integrates kernel autofs code and other in-kernel users with the user-visible autofs device ioctl ABI. It preserves the conventional split where UAPI definitions live under `uapi/` but kernel code can include a `<linux/...>` path.

## Risks

The wrapper itself has low implementation risk. The main risk is ABI drift in the included UAPI header, because changes there affect both user space and kernel ioctl handling. Removing or renaming this wrapper would break internal include paths.

## Test and Build Signals

Build signals include successful compilation of autofs code that includes `<linux/auto_dev-ioctl.h>`. Runtime signals are tied to autofs device ioctl behavior in the implementation, not to this wrapper. No build or test was run for this report.
