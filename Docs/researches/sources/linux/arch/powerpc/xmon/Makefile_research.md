# Research: sources/linux/arch/powerpc/xmon/Makefile

## Purpose
This Makefile defines how the PowerPC xmon monitor is built and which sanitizers/instrumentation are disabled to keep the low-level debugger small and safe.

## Important APIs/data structures
- Build flags:
  - `GCOV_PROFILE := n`
  - `KCOV_INSTRUMENT := n`
  - `UBSAN_SANITIZE := n`
  - `KASAN_SANITIZE := n`
  - `KCSAN_SANITIZE := n`
- Trace disabling:
  - `ccflags-remove-$(CONFIG_FUNCTION_TRACER) += $(CC_FLAGS_FTRACE)`
- Clang workaround:
  - `ccflags-$(CONFIG_CC_IS_CLANG) += -Wframe-larger-than=4096`
- Object lists:
  - always: `xmon.o nonstdio.o spr_access.o xmon_bpts.o`
  - optional disassembly: `ppc-dis.o ppc-opc.o` under `CONFIG_XMON_DISASSEMBLY`

## Control flow
- Kbuild consumes these assignments when entering the `xmon` directory.
- Sanitizers and function tracing are disabled before compiling the debugger objects.
- Disassembler support is added only when configured.

## Dependencies
- Kernel Kbuild variables and config symbols.
- `ppc-dis.o` depends on associated opcode tables and headers in the same directory.

## Integration points
- Ensures xmon’s console/debug code is not recursively traced or sanitizer-instrumented.
- The optional disassembly objects align with `dis-asm.h` and `ppc-dis.c`.

## Risks
- The Clang frame-size workaround is configuration-specific; removing it could reintroduce build failures or unusable stack footprints.
- Disabling instrumentation is essential for debugger safety; accidental re-enablement would be high risk.

## Test/build signals
- Build signal is successful compilation of xmon objects under both tracer and Clang configs.
- Presence or absence of `ppc-dis.o` follows `CONFIG_XMON_DISASSEMBLY`.
