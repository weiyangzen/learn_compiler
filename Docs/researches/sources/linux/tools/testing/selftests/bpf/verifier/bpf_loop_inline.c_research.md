# Research: sources/linux/tools/testing/selftests/bpf/verifier/bpf_loop_inline.c

## Purpose
This file validates verifier/JIT handling of `bpf_loop` inlining. It distinguishes loop calls that should be transformed into pseudo subprogram calls from calls that must remain helper calls because flags or callback identity are not constant.

## Important APIs/Data Structures
The file defines `BTF_TYPES`, `MAIN_TYPE`, `CALLBACK_TYPE`, `PSEUDO_CALL_INSN`, and `HELPER_CALL_INSN`. Test cases use `BPF_FUNC_loop`, `BPF_FUNC_jiffies64`, `BPF_PSEUDO_FUNC`, `.expected_insns`, `.unexpected_insns`, `.func_info`, `.btf_strings`, `.btf_types`, `.flags = F_NEEDS_JIT_ENABLED`, and `.fill_helper = bpf_fill_big_prog_with_loop_1`.

## Control Flow
Positive inline cases load a constant callback function pointer, pass zero flags, and expect the rewritten instruction stream to contain pseudo calls instead of helper calls. Non-inline cases introduce nonzero flags or non-constant callback choice. Stack-location tests inspect generated stores for loop variables across multiple loop sites and a subprogram.

## Dependencies
The cases depend on BTF function metadata, JIT availability, instruction rewrite inspection, and verifier fixups for pseudo function references.

## Integration Points
This file integrates verifier analysis, BTF func-info, subprogram layout, helper-call lowering, and JIT instruction generation. It is not only an accept/reject test; it checks emitted instruction patterns.

## Risks
Inlining is sensitive to instruction offsets, dead function accounting, stack layout, and callback constness. Small verifier/JIT rewrites can affect `.expected_insns` without changing high-level program validity.

## Test/Build Signals
Passing signals include accepted tracepoint programs with `runs = 0`, presence of `PSEUDO_CALL_INSN` when inlining is expected, presence of `HELPER_CALL_INSN` when not expected to inline, and matching BTF func-info offsets.
