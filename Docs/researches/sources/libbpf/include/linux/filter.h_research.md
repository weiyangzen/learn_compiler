# Research: sources/libbpf/include/linux/filter.h

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/include/linux/filter.h`
- Purpose: macro constructors for BPF instruction encoding.
- Key details: wraps `struct bpf_insn` initializers for ALU, mov, load/store, call, jump, map-fd/map-value, and 64-bit immediate forms; notable macros include `BPF_RAW_INSN`, `BPF_MOV64_IMM`, `BPF_LD_MAP_FD`, `BPF_CALL_REL`, `BPF_EXIT_INSN`, `BPF_JMP_IMM`, `BPF_JMP32_IMM`.
- Dependencies/integration: depends on `<linux/bpf.h>` for opcode constants and `struct bpf_insn`; these macros are ABI-relevant because they directly encode verifier-visible instructions.
- Risks/study notes: macro API is terse but easy to misuse with wrong register/opcode combinations; `BPF_LD_IMM64_RAW_FULL` expands to two instructions, which matters for array sizing and program offsets.
