# Research: sources/linux/arch/parisc/kernel/jump_label.c

## Purpose
`jump_label.c` implements the PA-RISC backend for static keys/jump labels by patching a site between `nop` and a short branch instruction.

## Important APIs/data structures
- `reassemble_17(int as17)`: encodes a 17-bit PA-RISC branch displacement into instruction bitfields.
- `arch_jump_label_transform(struct jump_entry *entry, enum jump_label_type type)`: the architecture hook used by the generic jump-label core.

## Control flow
- The function resolves the patch site with `jump_entry_code(entry)`.
- For `JUMP_LABEL_JMP`, it computes `target - addr - 8`, converts the word displacement with `reassemble_17()`, and emits a PA1.1 `b,n` instruction.
- For the false/static-disabled case, it emits `INSN_NOP`.
- `patch_text()` writes the chosen instruction into executable text.

## Dependencies
- Generic jump-label types from `linux/jump_label.h`.
- Text patching support from `asm/text-patching.h`.
- `INSN_NOP` and related constants from `asm/alternative.h`.

## Integration points
- Static key enable/disable paths call `arch_jump_label_transform()` when patching branch sites in core kernel or modules.
- The compact 17-bit branch encoding makes this file a low-level dependency for many runtime feature toggles that rely on jump labels.

## Risks
- The implementation only supports a 17-bit displacement and hard-fails with `BUG_ON()` if the branch target is out of range.
- The comment notes a possible wider-branch alternative for 64-bit CPUs, but it is not implemented here.
- Any encoding error in `reassemble_17()` would patch invalid branch instructions directly into live kernel text.

## Test/build signals
- Very small file with no internal runtime diagnostics besides `BUG_ON()`.
- Validation comes from successful static key toggling and absence of text-patching faults.
- Because it patches live instructions, coverage across both built-in code and modules is relevant.
