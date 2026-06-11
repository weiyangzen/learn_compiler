# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineSink.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineSink.h`
- Purpose: declares the new-PM machine sinking pass.
- Important symbols: `MachineSinkingPass(bool EnableSinkAndFold=false)`, `run`, and `printPipeline`.
- Dependencies: only `MachinePassManager.h` is visible here; actual behavior depends on machine CFG/dataflow analyses not exposed in this header.
- Integration role: small pass wrapper that can be inserted into the machine pass pipeline, optionally enabling sink-and-fold behavior.
- Risks: behavior is almost entirely opaque from the header; only configuration knob is `EnableSinkAndFold`.
- Study notes: useful as pipeline/API surface only; implementation file is needed for legality and profitability details.
