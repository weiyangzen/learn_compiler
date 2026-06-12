# Research: sources/linux/arch/x86/include/asm/cfi.h

## Purpose
Provides x86-specific control-flow integrity support, including BHI-related sealing helpers, FineIBT metadata accessors, and failure handling hooks.

## Important APIs/Data Structures
Key callable interfaces: `handle_cfi_failure`, `cfi_get_func_hash`, `cfi_get_func_arity`, `decode_fineibt_insn`. Important types or enums: `cfi_mode`, `pt_regs`, `bug_trap_type`. Notable macros/constants: `_ASM_X86_CFI_H`, `cfi_bhi`, `CFI_OFFSET`, `CFI_OFFSET`, `__bpfcall`, `cfi_get_offset`, `cfi_get_func_hash`, `CFI_NOSEAL`.

## Control Flow
The header mostly defines small accessors and macros that interpret function layout or instruction prefixes before handing control to trap/failure logic.

## Dependencies
Direct dependencies are `linux/bug.h`, `asm/ibt.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs x86 architecture support includes this header and then calls or expands the exported names directly.

## Risks
CFI logic is security-sensitive. A mistaken offset, hash interpretation, or instruction decode path can turn protection into false negatives or false positives.

## Test/Build Signals
Relevant signals are compile-time coupling to 2 include(s), 4 declared or inline API surface(s), 8 macro/constant definition(s), header size of about 169 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
