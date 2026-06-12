# Research: sources/linux/arch/arm/probes/kprobes/checkers-common.c

## Purpose
This file implements the shared stack-usage calculator callbacks referenced by ARM and Thumb checker tables. It converts matched addressing-mode variants into concrete `asi->stack_space` values or marks them as unknown.

## Important APIs/Data Structures
- `checker_stack_use_none()` marks instructions as not consuming additional stack space.
- `checker_stack_use_unknown()` marks instructions as unsafe for static stack analysis with `stack_space = -1`.
- `checker_stack_use_imm_0xx()`, `checker_stack_use_imm_x0x()`, and `checker_stack_use_imm_xxx()` decode immediate offsets for different instruction encodings.
- `checker_stack_use_stmdx()` computes stack usage for descending multiple-store forms from the register list and pre/post-index bits.
- `stack_check_actions[]` maps stack-use action IDs from `checkers.h` to decoder callbacks, with build-time variation for Thumb2 vs ARM.

## Control Flow
These functions are not called directly by probe preparation. Instead, `checkers-arm.c` and `checkers-thumb.c` run a small decode table over stack-relevant instructions and use `stack_check_actions[]` as the action vector. Each callback interprets the already matched encoding format, writes `asi->stack_space`, and returns `INSN_GOOD_NO_SLOT` because it only annotates metadata.

## Dependencies
- Shared decode types from `decode.h`.
- Architecture-specific action IDs from `decode-arm.h` and `decode-thumb.h`.
- Linux bit-count helpers such as `hweight32()`.

## Integration Points
- ARM and Thumb stack-checker files refer to these callbacks through the `STACK_USE_*` enum and `stack_check_actions`.
- `core.c` relies on the populated `stack_space` field to reject probes that may overrun the reserved exception stack budget.
- `opt-arm.c` incorporates `stack_space` into the synthesized optprobe template’s stack reservation.

## Risks
- Immediate field decoding differs by ISA and instruction family. Mis-decoding an offset would make both safety rejection and optprobe stack reservation incorrect.
- `stack_space = -1` is the conservative escape hatch; removing unknown classifications without proof would be dangerous.
- `checker_stack_use_stmdx()` encodes a specific interpretation of the pre/post-index bit for descending stack stores, so architecture semantics must remain aligned.

## Test/Build Signals
- The ARM and Thumb checker frontends target only stack-sensitive instruction classes, and the probe-registration path in `core.c` will reject out-of-range results coming from this file.
- Test suites include explicit stack-relative stores with `MAX_STACK_SIZE` boundary cases that should exercise these calculations.
