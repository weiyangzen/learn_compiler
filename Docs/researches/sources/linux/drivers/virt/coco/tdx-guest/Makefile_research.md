# Research: sources/linux/drivers/virt/coco/tdx-guest/Makefile

## Purpose
Builds the Intel TDX guest driver object.

## Important APIs/Data Structures
Contains `obj-$(CONFIG_TDX_GUEST_DRIVER) += tdx-guest.o`.

## Control Flow
Kbuild emits `tdx-guest.o` as built-in or module according to `CONFIG_TDX_GUEST_DRIVER`.

## Dependencies
Depends on local Kconfig and top-level TDX directory recursion.

## Integration Points
Connects `tdx-guest.c` to the kernel build.

## Risks
The parent directory is entered under the platform TDX symbol, so object build requires both parent recursion and local object selection.

## Test/Build Signals
Build with `CONFIG_INTEL_TDX_GUEST=y` and `CONFIG_TDX_GUEST_DRIVER=m` should produce `tdx-guest.ko`.
