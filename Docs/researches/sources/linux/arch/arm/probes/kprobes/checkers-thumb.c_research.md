# Research: sources/linux/arch/arm/probes/kprobes/checkers-thumb.c

## Purpose
This file implements Thumb-specific stack-usage checkers for both 32-bit Thumb-2 and 16-bit Thumb instruction classes. It narrows the stack-analysis problem to the encodings that can actually grow or consume the current stack in Thumb mode.

## Important APIs/Data Structures
- `t32_check_stack()` is a mini decode pass for relevant Thumb-2 store and block-transfer instructions.
- `t32_stack_checker[]` maps that checker onto `PROBES_T32_LDMSTM`, `PROBES_T32_LDRDSTRD`, and `PROBES_T32_LDRSTR`.
- `t16_check_stack()` computes stack use for 16-bit `push` by counting the register list.
- `t16_stack_checker[]` attaches `t16_check_stack()` to `PROBES_T16_PUSH`.

## Control Flow
For Thumb-2, `t32_check_stack()` first discards loads by filtering on bit 20, then classifies stack-sensitive stores:
- register-offset STR/STRB/STRH with SP involvement become `STACK_USE_UNKNOWN`
- negative SP-relative stores with immediate offsets compute a fixed stack cost
- STRD uses a dedicated scaled-immediate path
- STMDB SP-style forms use `STACK_USE_STMDX`
- everything else falls through to `STACK_USE_NONE`

For Thumb-1, the model is simpler: only `push` grows the stack in a way relevant to probe safety, so the checker computes `hweight32(reglist) * 4`.

## Dependencies
- Thumb decode metadata from `decode-thumb.h`.
- Shared checker action table from `checkers.h`.
- Generic decode execution from `decode.h`.

## Integration Points
- `actions-thumb.c` exports `kprobes_t32_checkers` and `kprobes_t16_checkers`, which point at the arrays defined here.
- `core.c` uses the resulting `stack_space` metadata to reject unsafe probes before installation.
- Thumb IT-state and execution tests in `test-thumb.c` include SP-relative store patterns that should reach these checkers.

## Risks
- Thumb-2 encoding matching is dense and mask-heavy; an incorrect mask could misclassify loads as stores or vice versa.
- The file intentionally treats many SP-relative register-offset stores as unknown because static stack movement is not derivable. Relaxing that conservatism would need proof.
- The 16-bit path assumes only `push` requires stack-growth accounting; changes in supported narrow encodings would require revisiting that assumption.

## Test/Build Signals
- Thumb test groups include load/store multiple, store single data item, and SP-relative instruction coverage that should validate the classification boundaries here.
- `core.c` safety rejection provides a runtime signal if these checkers report invalid stack usage.
