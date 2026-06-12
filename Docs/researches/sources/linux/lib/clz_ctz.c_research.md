# Research: sources/linux/lib/clz_ctz.c

## Purpose
`clz_ctz.c` provides weak libgcc-compatible count-leading-zero and count-trailing-zero helpers used by compiler builtins when an architecture does not provide stronger definitions.

## Important APIs and Data Structures
- Exported weak helpers: `__ctzsi2()`, `__clzsi2()`, `__clzdi2()`, and `__ctzdi2()`.
- Implementations use kernel bit helpers `__ffs()`, `fls()`, `fls64()`, and `__ffs64()`.

## Control Flow
Each helper maps directly to a kernel bit primitive and returns the bit count expected by GCC helper ABI. The weak symbol definitions allow arch-specific implementations to override them at link time.

## Dependencies
The file depends on `linux/kernel.h` bit helpers and export support.

## Integration Points
Compiler-generated calls for `__builtin_clz*()` and `__builtin_ctz*()` can resolve to these symbols in generic builds. Modules can also resolve them through exports.

## Risks
- C builtins usually define zero input as undefined; these helpers do not add explicit zero guards, so callers must honor the ABI expectation.
- Arch overrides must preserve the same return conventions.

## Test/Build Signals
- Build with compiler options/targets that emit libgcc helper calls.
- Tests should cover representative nonzero 32-bit and 64-bit values and confirm arch overrides link cleanly.
