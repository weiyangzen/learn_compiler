# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFInstrInfo.td

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFInstrInfo.td`
This is the main TableGen description of BPF instructions, patterns, predicates, pseudos, and custom DAG nodes. It defines custom SDNodes (`BPFcall`, `BPFbrcc`, `BPFmemcpy`, stack-arg nodes), subtarget predicates (`BPFHasALU32`, `BPFHasMovsx`, `BPFHasGotox`, etc.), operand classes, address patterns (`ADDRri`, `FIri`), all major ALU/load/store/branch/call/atomic instructions, and many legalization patterns bridging IR ops to BPF machine ops. Integration-wise, it is the schema feeding generated selector/MC/MI support and mirrors many feature-gated choices from `BPFISelLowering.cpp`. Risks/study focus: many verifier-driven special cases live here too, including immediate-store sign/zero-extension subtleties, atomic opcode mappings, `Select`/`MEMCPY`/`LDIMM64` pseudos, and ALU32 vs non-ALU32 divergence.
