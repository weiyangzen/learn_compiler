# Research: sources/linux/arch/arm64/include/asm/jump_label.h

## Purpose
Defines the arm64 static-branch and jump-label assembly format, including jump-table records and the architecture implementations of `arch_static_branch*()`.

## Important APIs/Data Structures
- Functions and entry points: `arch_static_branch`, `arch_static_branch_jump`, `goto`.
- Important macros/constants: `__ASM_JUMP_LABEL_H`, `HAVE_JUMP_LABEL_BATCH`, `JUMP_LABEL_NOP_SIZE`, `JUMP_TABLE_ENTRY`, `ARCH_STATIC_BRANCH_ASM`.

## Control Flow
The runtime path is encoded through `asm goto`: start with a `nop` or direct branch, describe the site in `__jump_table`, and let jump-label patching rewrite the instruction stream later.

## Dependencies
- Direct header dependencies: `<linux/types.h>`, `<asm/insn.h>`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Used by the generic static key system and shares instruction-size constants with the arm64 instruction helpers.

## Risks
Jump-label bugs alter live code patching and branch reachability. Errors often appear only after keys flip at runtime.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
