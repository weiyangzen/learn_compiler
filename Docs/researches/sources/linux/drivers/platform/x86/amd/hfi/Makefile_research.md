# Research: sources/linux/drivers/platform/x86/amd/hfi/Makefile

## Purpose
This Makefile builds the AMD HFI driver object when `CONFIG_AMD_HFI` is enabled.

## Important APIs/Data Structures
The mapping is `obj-$(CONFIG_AMD_HFI) += amd_hfi.o` and `amd_hfi-objs := hfi.o`.

## Control Flow
kbuild composes `hfi.o` into `amd_hfi.o` for built-in linkage when the bool symbol is enabled.

## Dependencies
It depends on `AMD_HFI` from Kconfig and on `hfi.c` compiling with the enabled kernel scheduler and ACPI options.

## Integration Points
It connects the HFI Kconfig symbol to the implementation file under the AMD platform/x86 build.

## Risks
Object naming must remain consistent with module/init symbols and Kconfig help. Since `AMD_HFI` is bool, module naming is not relevant unless the symbol type changes.

## Test/Build Signals
Build with `CONFIG_AMD_HFI=y` should produce `drivers/platform/x86/amd/hfi/amd_hfi.o`; disabled builds should skip the directory object.
