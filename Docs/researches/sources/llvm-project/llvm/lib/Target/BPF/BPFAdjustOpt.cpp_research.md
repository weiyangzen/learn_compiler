# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFAdjustOpt.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFAdjustOpt.cpp`
Purpose: adjusts optimized IR to remain friendlier to the BPF kernel verifier.
Important symbols/configuration: hidden flags `bpf-disable-serialize-icmp` and `bpf-disable-avoid-speculation`; `adjustICmpToBuiltin()` rewrites some compares to `llvm.bpf.compare`; `serializeICMPInBB`/`serializeICMPCrossBB` add passthrough barriers; `avoidSpeculation()` blocks hoisting across control flow; `insertPassThrough()` materializes `llvm.bpf.passthrough`.
Dependencies: `BPFCORE.h`, BPF intrinsics, `PatternMatch`.
Integration role: defensive IR shaping pass before later cleanup restores builtins back to normal IR.
Risks: heuristic and verifier-specific; it intentionally perturbs canonical IR and depends on later cleanup pass to remove passthrough/compare builtins.
Study notes: understand this together with `BPFCheckAndAdjustIR.cpp`, which removes the temporary builtins.
