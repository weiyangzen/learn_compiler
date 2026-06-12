# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_cfg.c

## Purpose
This verifier file tests control-flow graph validation. It covers unreachable instructions, out-of-range jumps, back edges, conditional loops, and unconditional loops after conditional branches.

## Important APIs and Data Structures
The file contains naked socket programs named `unreachable`, `unreachable2`, `out_of_range_jump`, `out_of_range_jump2`, `loop_back_edge`, `loop2_back_edge`, `conditional_loop`, `conditional_loop2`, `uncond_loop_after_cond_jmp`, and `uncond_loop_in_subprog_after_cond_jmp`. Expected messages include `unreachable`, `jump out of range`, `back-edge`, and `infinite loop detected`.

## Control Flow
Each program uses inline assembly jumps to create one specific CFG shape. The verifier should reject malformed or unsafe CFGs and accept only the annotated safe case.

## Dependencies
The source depends on socket verifier CFG validation and `bpf_misc.h` annotations.

## Integration Points
The verifier runner checks each section's load result and expected diagnostic text.

## Risks
Verifier loop support and CFG diagnostics evolve over time. Instruction numbering and message wording can affect the annotations.

## Test/Build Signals
Expected signals are verifier failures for unreachable/out-of-range/back-edge/infinite-loop cases and success where annotated.
