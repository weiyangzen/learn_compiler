# Research: sources/linux/arch/arm64/include/asm/esr.h

## Purpose
Defines the architecture's ESR/DISR exception-syndrome encodings and provides helpers for decoding common trap classes and fault syndromes.

## Important APIs/Data Structures
- Functions and entry points: `esr_brk_comment`, `esr_is_data_abort`, `esr_is_cfi_brk`, `esr_is_ubsan_brk`, `esr_fsc_is_translation_fault`, `esr_fsc_is_permission_fault`, `esr_fsc_is_access_flag_fault`, `esr_fsc_is_excl_atomic_fault`, ....
- Important macros/constants: `__ASM_ESR_H`, `ESR_ELx_EC_UNKNOWN`, `ESR_ELx_EC_WFx`, `ESR_ELx_EC_CP15_32`, `ESR_ELx_EC_CP15_64`, `ESR_ELx_EC_CP14_MR`, `ESR_ELx_EC_CP14_LS`, `ESR_ELx_EC_FP_ASIMD`, `ESR_ELx_EC_CP10_ID`, `ESR_ELx_EC_PAC`, ....

## Control Flow
Most behavior is table-like constant definition, but a set of inline decoders turns ESR values into actionable predicates such as data-abort detection, translation/permission/access-flag classification, special BRK decoding, and system-register extraction.

## Dependencies
- Direct header dependencies: `<asm/memory.h>`, `<asm/sysreg.h>`, `<asm/types.h>`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Central to exception handling, debug traps, sanitizers, page-fault handling, and userspace instruction emulation.

## Risks
ESR decoding is the vocabulary of exception handling. One bad mask or shift changes which handler logic runs for an entire trap class.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
