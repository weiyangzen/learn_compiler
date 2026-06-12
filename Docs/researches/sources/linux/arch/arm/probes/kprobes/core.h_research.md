# Research: sources/linux/arch/arm/probes/kprobes/core.h

## Purpose
This header defines the architecture-local kprobes constants and exports needed by the ARM backend implementation files. It centralizes breakpoint encodings, shared decoder/action declarations, and the conditional split between ARM and Thumb probe backends.

## Important APIs/Data Structures
- Breakpoint constants:
  - `KPROBE_ARM_BREAKPOINT_INSTRUCTION`
  - `KPROBE_THUMB16_BREAKPOINT_INSTRUCTION`
  - `KPROBE_THUMB32_BREAKPOINT_INSTRUCTION`
- `kprobes_remove_breakpoint(void *addr, unsigned int insn)` is the synchronized text-unpatch helper implemented in `core.c`.
- `kprobe_decode_ldmstm()` is declared for use by ARM and Thumb action files.
- `kprobe_decode_insn_t` defines the function-pointer signature for ISA-specific decode entry points.
- Conditional externs expose either:
  - `kprobes_t32_actions`, `kprobes_t16_actions`, `kprobes_t32_checkers`, `kprobes_t16_checkers`
  - or `kprobes_arm_actions`, `kprobes_arm_checkers`

## Control Flow
This header does not execute logic, but it determines the backend dispatch shape used by `core.c`. `arch_prepare_kprobe()` selects one of the extern action/checker bundles declared here based on build mode and target instruction width, and later trap handling depends on the breakpoint constants declared here.

## Dependencies
- Generic ARM kprobe types from `asm/kprobes.h`.
- Shared decode types from `decode.h`.

## Integration Points
- `core.c` includes this header to choose decode and runtime handler tables.
- `actions-common.c` exports `kprobe_decode_ldmstm()` against this declaration.
- `actions-arm.c` and `actions-thumb.c` define the action/checker tables declared here.

## Risks
- Breakpoint constants must remain reserved exclusively for kprobes, as the comment notes. Reuse elsewhere would break trap routing.
- Build-time exclusivity between ARM and Thumb backends is encoded here. Callers must not assume both sets of externs exist in the same build.

## Test/Build Signals
- Successful linkage of `core.c` depends on the correct ISA-specific externs matching the Makefile’s object selection.
- The test harnesses rely on these breakpoint encodings being recognized by the undef hooks installed in `core.c`.
