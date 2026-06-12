# Research: sources/linux/tools/perf/trace/beauty/arch/x86/include/uapi/asm/prctl.h

## Purpose
This header supplies x86 `arch_prctl` command constants to perf trace beauty code, allowing syscall arguments to be formatted as symbolic names.

## Important APIs/data structures
The file defines numeric command macros including `ARCH_SET_GS`, `ARCH_SET_FS`, `ARCH_GET_FS`, `ARCH_GET_GS`, CPUID controls, extended state permission commands, VDSO mapping commands, tagged address commands, shadow-stack commands, and shadow-stack feature bits `ARCH_SHSTK_SHSTK` and `ARCH_SHSTK_WRSS`.

## Control flow
There is no runtime control flow. The header only guards and exposes constants through preprocessor definitions.

## Dependencies
The file is standalone apart from include guards and Linux syscall-note licensing. It is consumed by generation scripts or generated arrays used by `arch_prctl.c`.

## Integration points
`arch_prctl.c` includes generated arrays derived from these constants and uses them through `strarrays__scnprintf()` to render `arch_prctl` code arguments.

## Risks
Out-of-date constants will make perf trace print unknown numeric values for newer commands or wrong names for changed values. The command ranges are sparse, so generators must preserve offsets correctly.

## Test/build signals
Build success confirms consumers can include the header. Runtime signal is `perf trace` showing names such as `ARCH_SET_FS` or shadow-stack commands instead of raw hex codes.
