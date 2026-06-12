# Research: sources/linux/drivers/net/dsa/mxl862xx/Makefile

## Purpose

This Makefile fragment connects the MaxLinear MxL862xx DSA driver sources to the kernel build system.

## Important APIs and Data Structures

- `obj-$(CONFIG_NET_DSA_MXL862) += mxl862xx_dsa.o` builds the driver object when the Kconfig option is enabled.
- `mxl862xx_dsa-y := mxl862xx.o mxl862xx-host.o` links the core driver object with the host transport implementation.

## Control Flow

There is no runtime control flow. Kernel kbuild uses the configuration symbol to decide whether to compile and link the listed objects.

## Dependencies

The Makefile depends on `CONFIG_NET_DSA_MXL862` from the corresponding Kconfig file. It references `mxl862xx.o`, which is outside this work item, and `mxl862xx-host.o`, which is included in this work item.

## Integration Points

This file integrates the MxL862xx directory with the broader `drivers/net/dsa` build. The combined `mxl862xx_dsa.o` contains both the DSA-facing implementation and firmware host API transport.

## Risks

If a required object is omitted, symbols declared in headers may fail to link or driver functionality may be missing. If object names drift from source filenames, kbuild fails. The Makefile does not conditionally separate optional features.

## Test and Build Signals

The key signal is a successful kernel or module build with `CONFIG_NET_DSA_MXL862` enabled. Link errors would identify missing implementation objects or unresolved symbols.
