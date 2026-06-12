# Research: sources/linux/arch/sparc/include/asm/jump_label.h

## Purpose
Defines the SPARC static-branch/jump-label encoding used by the kernel’s runtime patching infrastructure.

## Important APIs/Data Structures
- `JUMP_LABEL_NOP_SIZE`.
- Inline emitters `arch_static_branch()` and `arch_static_branch_jump()` using `asm goto`.
- `jump_label_t` and `struct jump_entry` with `code`, `target`, and `key` fields.

## Control Flow
Compilation emits either NOP-based or branch-based sequences plus a `__jump_table` record. Runtime jump-label code can patch the instruction site referenced by `jump_entry` to flip the branch behavior without recompiling.

## Dependencies
- Depends on Linux static key infrastructure and SPARC assembler semantics.

## Integration Points
Used by tracepoints, scheduler fast paths, and any feature guarded by `static_branch_*` on SPARC.

## Risks
Instruction-size and relocation-layout assumptions must stay exact. Any mismatch between emitted `.word` layout and runtime patching logic can corrupt text or mispatch branches.

## Test/Build Signals
Build signal is successful static key compilation with `asm goto`. Runtime signal is correct enable/disable behavior of static branches under tracing or feature toggles.
