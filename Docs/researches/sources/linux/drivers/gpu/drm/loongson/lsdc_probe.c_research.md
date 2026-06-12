# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_probe.c

## Purpose
Provides CPU processor ID detection helpers used by Loongson debug/probe diagnostics.

## Important APIs/Data Structures
Exports `loongson_cpu_get_prid(u8 *imp, u8 *rev)`. It defines masks and shifts for implementation and revision fields plus architecture-specific constants for LoongArch and MIPS IDs.

## Control Flow
The function reads PRID through `cpucfg` on LoongArch or `mfc0 $15` on MIPS, extracts implementation and revision into optional output pointers, and returns the raw PRID value. On other compile targets the raw value remains zero.

## Dependencies
Depends on architecture inline assembly under `__loongarch__` or `__mips__`, and central driver include context.

## Integration Points
Used by `lsdc_debugfs.c` to print CPU identity in the `chips` debugfs file. It is not used to select the PCI chip descriptor in the listed code; that comes from PCI ID driver data.

## Risks
Under `COMPILE_TEST` on non-LoongArch/MIPS, it returns zero because no assembly path runs. Constants for specific CPU IDs are defined but not used in this file.

## Test/Build Signals
Build signal is architecture-guarded assembly compiling. Runtime signal is debugfs reporting nonzero CPU implementation/revision on supported architectures.
