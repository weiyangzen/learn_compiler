# Research: sources/linux/arch/xtensa/boot/dts/Makefile

## Purpose
Registers Xtensa device-tree source files so the build emits matching DTB artifacts.

## Important APIs/Data Structures
- Build variables and targets defined here include `dtb-$(CONFIG_OF) += $(addsuffix .dtb, $(CONFIG_BUILTIN_DTB_NAME))`; `dtb-	:= $(patsubst $(src)/%.dts,%.dtb, $(wildcard $(src)/*.dts))`.

## Control Flow
- Control flow is build-system driven rather than runtime-driven; make/Kbuild evaluates the assignments and targets in file order to decide artifacts and sub-build participation.

## Dependencies
- Compile-time dependencies are gated by configuration symbols including `CONFIG_OF`, `CONFIG_BUILTIN_DTB_NAME`, `CONFIG_OF_ALL_DTBS`.
- The build behavior also depends on surrounding make variables and targets such as `dtb-$(CONFIG_OF) += $(addsuffix .dtb, $(CONFIG_BUILTIN_DTB_NAME))`; `dtb-	:= $(patsubst $(src)/%.dts,%.dtb, $(wildcard $(src)/*.dts))`.

## Integration Points
- Its primary integration point is the Linux build/config pipeline: the statements here determine which objects, headers, defaults, or binary artifacts become part of the architecture build.

## Risks
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- The file is consumed directly by Kbuild/Kconfig; representative statements include `dtb-$(CONFIG_OF) += $(addsuffix .dtb, $(CONFIG_BUILTIN_DTB_NAME))`; `dtb-	:= $(patsubst $(src)/%.dts,%.dtb, $(wildcard $(src)/*.dts))`.
- Configuration sensitivity is visible through `CONFIG_OF`, `CONFIG_BUILTIN_DTB_NAME`, `CONFIG_OF_ALL_DTBS`.
