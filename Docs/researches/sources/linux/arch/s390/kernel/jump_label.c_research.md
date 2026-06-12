# Research: sources/linux/arch/s390/kernel/jump_label.c

## Purpose
Implements s390 static-key/jump-label patching by rewriting six-byte `brcl` instructions between branch-enabled and nop-like encodings.

## Important APIs/Data Structures
- `struct insn { u16 opcode; s32 offset; } __packed`: exact encoding model for a jump-label site.
- `arch_jump_label_transform()`, `arch_jump_label_transform_queue()`, and `arch_jump_label_transform_apply()`: architecture hooks required by the generic jump-label core.
- Internal helpers `jump_label_make_nop()`, `jump_label_make_branch()`, `jump_label_transform()`, and `jump_label_bug()`.

## Control Flow
- `jump_label_transform()` computes the expected old instruction and desired new instruction based on `enum jump_label_type`.
- It verifies that the live kernel text matches the expected bytes before patching; mismatch triggers `jump_label_bug()`, which prints details and panics.
- `arch_jump_label_transform()` performs one transformation then synchronizes instruction visibility with `text_poke_sync()`.
- The queued form applies the transformation immediately but defers the global sync until `arch_jump_label_transform_apply()`.

## Dependencies
- Depends on generic jump-label metadata (`struct jump_entry`) and s390 kernel text patching helpers.
- Includes `asm/ipl.h` because the architecture text-write helper stack is shared with other live-patching users.

## Integration Points
- The generic static-key framework calls these hooks whenever a branch site needs enabling or disabling.
- The code shares text-patching infrastructure with ftrace, kprobes, and nospec branch rewriting.

## Risks
- The live-text verification is deliberately strict; unexpected compiler/codegen differences will panic rather than risk patching the wrong bytes.
- The code assumes the target displacement fits the instruction’s relative encoding.
- Because this patches executable kernel text, stale synchronization would lead to CPUs executing a mixture of old and new instructions.

## Test/Build Signals
- Build integration is small but architecture-critical because generic static keys depend on these hooks.
- Runtime validation comes from toggling static keys and observing correct behavior without panics or instruction faults.
