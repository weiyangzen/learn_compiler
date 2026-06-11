# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFMIPeephole.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFMIPeephole.cpp`
Contains two machine-function passes: a pre-RA SSA peephole (`BPFMIPeephole`) and a pre-emit cleanup pass (`BPFMIPreEmitPeephole`). The first removes redundant zero-extension sequences (`MOV_32_64; SLL 32; SRL 32`) and some standalone `MOV_32_64` by proving the source comes from 32-bit-def chains, including recursive PHI/COPY tracing. The second removes identical `MOV_rr`, rewrites out-of-range branches to `JMPL` or extra blocks, inserts missing caller-saved spills for `bpf_fastcall`, removes degenerate `may_goto` inline asm, appends `RET` after `bpf_unreachable`, and expands stack-argument pseudos. This file is heavily verifier and ISA-version aware; study the branch-distance and zero-extension logic carefully because it patches codegen after generic allocation/scheduling decisions.
