# Research: sources/linux/arch/x86/include/asm/stackprotector.h

## Purpose
Provides a thin wrapper/ABI header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `boot_init_stack_canary`, `cpu_init_stack_canary`
- Notable macros/constants: `_ASM_STACKPROTECTOR_H`

## Control Flow
Inline helpers like `boot_init_stack_canary`, `cpu_init_stack_canary` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_STACKPROTECTOR_H` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/tsc.h`, `asm/processor.h`, `asm/percpu.h`, `asm/desc.h`, `linux/sched.h`

## Integration Points
- Integration is primarily through inclusion: other x86 headers and C files depend on these constants/types to stay ABI-compatible.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere stackprotector.h is included.
