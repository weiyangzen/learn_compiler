# Research: sources/linux/arch/x86/include/asm/sync_bitops.h

## Purpose
Provides a declaration-heavy architecture header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `sync_set_bit`, `sync_clear_bit`, `sync_change_bit`, `sync_test_and_set_bit`, `sync_test_and_clear_bit`, `sync_test_and_change_bit`
- Notable macros/constants: `_ASM_X86_SYNC_BITOPS_H`, `ADDR`, `sync_test_bit`

## Control Flow
Inline helpers like `sync_set_bit`, `sync_clear_bit`, `sync_change_bit`, `sync_test_and_set_bit`, `sync_test_and_clear_bit` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SYNC_BITOPS_H`, `ADDR`, `sync_test_bit` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/rmwcc.h`

## Integration Points
- Integration is primarily through inclusion: other x86 headers and C files depend on these constants/types to stay ABI-compatible.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere sync_bitops.h is included.
