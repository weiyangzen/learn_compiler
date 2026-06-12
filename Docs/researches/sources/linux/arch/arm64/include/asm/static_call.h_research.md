# Research: sources/linux/arch/arm64/include/asm/static_call.h

## Purpose
This header defines the arm64 trampoline shape used by the generic static-call infrastructure.

## Important APIs/data structures
The main macros are `__ARCH_DEFINE_STATIC_CALL_TRAMP(name, target)`, `ARCH_DEFINE_STATIC_CALL_TRAMP(name, func)`, `ARCH_DEFINE_STATIC_CALL_NULL_TRAMP(name)`, and `ARCH_DEFINE_STATIC_CALL_RET0_TRAMP(name)`. The generated trampoline emits a BTI-C hint, loads the target from nearby `.rodata` into `x16`, and branches to it.

## Control flow
The runtime flow of a trampoline is fixed: execute BTI landing-pad hint, materialize the literal pool address with `adrp`/`ldr`, and branch through `x16`. The macros differ only in the target symbol they embed.

## Dependencies
It depends on the generic static-call infrastructure to invoke these macros and on arm64 BTI instruction support conventions.

## Integration points
Any static-call site on arm64 eventually lands in trampolines shaped by this header. The `NULL` and `RET0` variants integrate with generic static-call fallback behavior.

## Risks
The emitted assembly is performance- and control-flow-sensitive. BTI correctness matters on systems enforcing branch-target identification. Literal-pool placement and section attributes must also remain compatible with kernel text patching.

## Test/build signals
Validation comes from successful static-call patching and invocation on arm64 builds, especially with BTI enabled. There are no runtime checks in the trampoline itself.
