# Research: sources/linux/include/linux/align.h

## Purpose
This header is a thin Linux include wrapper that exposes alignment helpers from the vDSO alignment header.

## Important APIs/Data Structures
It does not define new APIs itself; it includes `<vdso/align.h>`.

## Control Flow
There is no runtime flow. Inclusion forwards compile-time alignment macros/helpers from the vDSO header.

## Dependencies
It depends entirely on `vdso/align.h`.

## Integration Points
Kernel code can include `linux/align.h` as the Linux namespace entry point for shared alignment definitions.

## Risks
Any behavior changes come from the vDSO header. Include ordering or missing vDSO definitions would break consumers.

## Test/Build Signals
Build coverage of users including `linux/align.h` is the primary signal.
