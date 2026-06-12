# Research: sources/linux/arch/s390/include/asm/jump_label.h

## Purpose
Implements s390 static-key jump labels by emitting patchable `brcl` sites and the matching `__jump_table` metadata.

## Important APIs/data structures
The main entry points are `arch_static_branch()` and `arch_static_branch_jump()`, along with `JUMP_LABEL_NOP_SIZE` and the compiler-compatibility constraint macro `JUMP_LABEL_STATIC_KEY_CONSTRAINT`.

## Control flow
Each helper emits a branch instruction that is initially either no-op or taken, then records both instruction and target offsets in `__jump_table`. Generic jump-label patching later rewrites the branch behavior without changing the surrounding C control structure.

## Dependencies
Depends on `struct static_key` from the generic jump-label include graph and on compiler-specific operand constraints, especially the Clang/GCC split in the header.

## Integration points
Used by static branches across the kernel on s390, including other headers in this subset like `asm/pai.h` and `asm/pci_insn.h` that use static keys.

## Risks
The branch encoding and metadata layout must stay consistent with the generic jump-label patcher. Constraint mismatches across compiler versions are a known risk, which is why the file carries compiler-conditional operand rules.

## Test/build signals
Signals include successful builds under supported GCC and Clang versions plus runtime toggling of static keys without crashes. Performance-sensitive subsystems depending on static branches provide indirect coverage.
