# Research: sources/linux/arch/arm/kernel/jump_label.c

## Purpose
Implements ARM runtime patching for static keys by switching sites between branch and NOP instructions.

## Important APIs/Data Structures
Defines internal `__arch_jump_label_transform()` and exports `arch_jump_label_transform()`. Uses `struct jump_entry`, `enum jump_label_type`, `arm_gen_branch()`, `arm_gen_nop()`, `__patch_text_early()`, and `patch_text()`.

## Control Flow
Given a jump-label entry and target type, the file chooses either a branch to `entry->target` or an ARM NOP. Static/early transformations use the early patching helper, while normal runtime updates go through `patch_text()`.

## Dependencies
Depends on ARM instruction generators and text patching services.

## Integration Points
Serves as the architecture backend for Linux static key infrastructure, allowing dynamic feature toggles to patch hot paths efficiently.

## Risks
Incorrect instruction generation or patching timing corrupts executable text. The distinction between early and runtime patching is important for safety before full patching infrastructure is up.

## Test/Build Signals
Working static-key enable/disable behavior is the runtime signal. There are no file-local diagnostics beyond whatever patching helpers provide.
