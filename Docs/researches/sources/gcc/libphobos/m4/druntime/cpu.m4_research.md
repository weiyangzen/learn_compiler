# Research: sources/gcc/libphobos/m4/druntime/cpu.m4

## Purpose
This macro file maps `target_cpu` values to druntime CPU conditionals and probes whether GCC atomic builtins are available in sizes the runtime depends on.

## Important APIs/data structures
- Macros: `DRUNTIME_CPU_SOURCES`, `DRUNTIME_ENABLE_ATOMIC_BUILTINS`.
- Conditionals: `DRUNTIME_CPU_AARCH64`, `DRUNTIME_CPU_ARM`, `DRUNTIME_CPU_LOONGARCH`, `DRUNTIME_CPU_MIPS`, `DRUNTIME_CPU_POWERPC`, `DRUNTIME_CPU_X86`, `DRUNTIME_CPU_SYSTEMZ`, `DRUNTIME_CPU_S390`.
- Substitutions: `DCFG_HAVE_ATOMIC_BUILTINS`, `DCFG_HAVE_64BIT_ATOMICS`.

## Control flow
- `DRUNTIME_CPU_SOURCES` parses `target_cpu` into one canonical CPU family and exposes Automake conditionals for source selection.
- `DRUNTIME_ENABLE_ATOMIC_BUILTINS` performs a sequence of D link tests for 1-, 2-, 4-, and 8-byte `__atomic_*` builtins.
- It only enables `DCFG_HAVE_ATOMIC_BUILTINS` if byte/short/int operations all work, and separately tracks 64-bit atomic support.

## Dependencies
- Depends on `target_cpu` from canonical configure tuples.
- Uses D-language link probes importing `gcc.builtins`.

## Integration points
- Drives selection of architecture-specific assembly in druntime Makefiles.
- Feeds generated config booleans that affect runtime atomic implementations in D code.

## Risks
- CPU parsing is explicit and finite; new GCC target names require updates here or they fall through unrecognized.
- Atomic support is treated as an all-or-nothing contract for smaller widths, which is pragmatic but can hide partially functional targets.

## Test/build signals
- The resulting `DRUNTIME_CPU_*` conditionals are directly visible in generated Makefiles.
- Atomic probe outcomes are strong build signals because they decide whether runtime code can assume compiler intrinsic support.
