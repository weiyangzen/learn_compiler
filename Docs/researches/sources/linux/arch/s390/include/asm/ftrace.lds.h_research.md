# Research: sources/linux/arch/s390/include/asm/ftrace.lds.h

## Purpose
Provides linker-script helpers for reserving text space used by s390 ftrace hotpatch trampolines.

## Important APIs/data structures
Defines `SIZEOF_MCOUNT_LOC_ENTRY`, `SIZEOF_FTRACE_HOTPATCH_TRAMPOLINE`, `FTRACE_HOTPATCH_TRAMPOLINES_SIZE(n)`, and `FTRACE_HOTPATCH_TRAMPOLINES_TEXT`, plus a local `DIV_ROUND_UP` fallback.

## Control flow
There is no runtime flow. The macros expand inside linker scripts to compute how many trampoline slots are needed from the `__mcount_loc` table and then carve aligned executable text space when `CONFIG_FUNCTION_TRACER` is enabled.

## Dependencies
Tied directly to the ftrace callsite format in `asm/ftrace.h` and to module/core linker scripts that include this header.

## Integration points
Used when laying out s390 kernel or module text so runtime patching has a reserved trampoline pool. `asm/module.h` tracks the resulting start/end pointers inside `mod_arch_specific`.

## Risks
If the size formulas diverge from the actual trampoline implementation, modules can under-allocate executable patch space and fail later during tracing enablement. Linker-only code is also easy to overlook in review because it has no runtime call sites.

## Test/build signals
The main signal is successful link-time layout for tracer-enabled kernels and modules. Runtime confirmation comes when enabling function tracing does not exhaust or overlap hotpatch trampoline storage unexpectedly.
