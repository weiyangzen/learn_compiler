# Research: sources/linux/arch/arm64/kernel/jump_label.c

## Purpose
Implements arm64 static-key/jump-label patching.

## Important APIs/Data Structures
Exports `arch_jump_label_transform_queue()` and `arch_jump_label_transform_apply()`. The key inputs are `struct jump_entry` and `enum jump_label_type`.

## Control Flow
Queued transforms synthesize either a direct branch to the jump-label target or a NOP at the jump-entry site and patch it with `aarch64_insn_patch_text_nosync()`. `arch_jump_label_transform_apply()` then calls `kick_all_cpus_sync()` so all CPUs observe the updated instruction stream.

## Dependencies
Depends on generic jump-label metadata plus arm64 instruction generation and text-patching helpers.

## Integration Points
Serves the static-key core used throughout the kernel for low-overhead feature toggles, including arm64-specific static branches such as MPAM and paravirtualization enablement.

## Risks
The patching path is intentionally minimal, so it trusts higher layers to serialize updates correctly. Incorrect branch synthesis or missed global synchronization would leave some CPUs executing stale static-key state.

## Test/Build Signals
No explicit runtime logging. The build signal is that queued transforms always return `true`, leaving synchronization to the apply hook.
