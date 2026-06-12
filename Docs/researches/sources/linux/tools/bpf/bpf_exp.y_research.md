# Research: sources/linux/tools/bpf/bpf_exp.y

## Purpose
This bison parser implements the classic BPF assembler backend. It parses assembly instructions and labels, emits `struct sock_filter` instructions, resolves symbolic jumps, and prints either tcpdump-style decimal blobs or C initializer rows.

## Important APIs/Data Structures
Key data includes `enum jmp_type`, `out[BPF_MAXINSNS]`, `curr_instr`, and four label arrays: definitions, true-branch labels, false-branch labels, and absolute jump labels. The main public function is `bpf_asm_compile(FILE *fp, bool cstyle)`. Helper stages are `bpf_stage_1_insert_insns()` and `bpf_stage_2_reduce_labels()`.

## Control Flow
Grammar productions call `bpf_set_curr_instr()` for each parsed instruction and attach labels with `bpf_set_curr_label()` or `bpf_set_jmp_label()`. After parsing, `bpf_reduce_k_jumps()`, `bpf_reduce_jt_jumps()`, and `bpf_reduce_jf_jumps()` resolve label names to instruction-relative offsets. The printer emits either `<len>,code jt jf k,...` or `{ code, jt, jf, k }` rows.

## Dependencies
It depends on bison, the flex lexer, `linux/filter.h`, and classic BPF opcode definitions. It assumes classic BPF constraints such as `BPF_MAXINSNS`, 8-bit conditional jump offsets, and `struct sock_filter` layout.

## Integration Points
`bpf_asm.c` calls `bpf_asm_compile()`. The Makefile generates and links this parser with the lexer into the `bpf_asm` binary. Its output is accepted by `bpf_dbg`, socket filters, and other classic BPF consumers.

## Risks
Forward and backward unconditional jumps are stored in 32-bit `k`, but conditional `jt/jf` offsets must be forward and fit in 0..255; out-of-range labels abort. Memory allocation uses `assert()`, so behavior depends on assertions being active. Grammar support is intentionally classic BPF, not eBPF.

## Test/Build Signals
Successful bison generation and binary linking are build signals. Functional checks should assemble filters with labels, two-way branches, one-way branch aliases like `jneq`, immediate and memory loads, ALU ops, `ret` forms, and `ldxb` constraints.
