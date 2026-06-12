# Research: sources/linux/arch/riscv/kernel/jump_label.c

## Purpose
Implements static-branch jump label patching for RISC-V by rewriting branch sites between `nop` and `jal`.

## Important APIs/Data Structures
- `arch_jump_label_transform_queue(struct jump_entry *entry, enum jump_label_type type)`.
- `arch_jump_label_transform_apply()`.
- Uses `text_mutex`, `patch_insn_write()`, and `flush_icache_all()`.

## Control Flow
For each jump label entry, the code computes the branch-site address. If enabling the branch, it computes the `jal` immediate fields and checks that the target is aligned and within range. If disabling, it chooses `RISCV_INSN_NOP4`. During very early boot it sets `riscv_patch_in_stop_machine` and patches directly without taking `text_mutex`; otherwise it serializes through `text_mutex`. A later apply hook flushes the entire icache.

## Dependencies
Depends on generic jump label metadata, the architecture text-patching backend in `patch.c`, and instruction encoding constants.

## Integration Points
Shares patching infrastructure and locking conventions with ftrace, alternatives, and kprobes text modification paths.

## Risks
- Range/encoding mistakes produce invalid control flow immediately at the patched site.
- Early boot and post-boot patching use slightly different synchronization rules, so regressions can become timing-sensitive.

## Test/Build Signals
- Runtime signals are correct static-key behavior and absence of patching warnings for out-of-range targets.
