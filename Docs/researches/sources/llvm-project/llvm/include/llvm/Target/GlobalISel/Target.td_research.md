# Research: sources/llvm-project/llvm/include/llvm/Target/GlobalISel/Target.td

Source group: `group-006240-c93aa2299af8`
Grouped report: `Docs/researches/groups/group-006240-c93aa2299af8_research.md`

## `sources/llvm-project/llvm/include/llvm/Target/GlobalISel/Target.td`
- Purpose: target-independent TableGen support types specifically for GlobalISel matcher generation.
- Important symbols/configuration: `LLT` plus a few predefined instances (`s32`, `s64`, `v2s64`, etc.) provide low-level types for matchers. `GIComplexOperandMatcher<LLT, matcherfn>` models GlobalISel complex operand matching and names the C++ selector hook. `GICustomOperandRenderer<rendererfn>` models custom emission/rendering of matched operands into output instructions.
- Dependencies: relies on `Instruction`, `MachineOperand`, `MachineInstrBuilder`, and low-level type concepts; it also interoperates with `GIComplexPatternEquiv` / `GISDNodeXFormEquiv` from `SelectionDAGCompat.td`.
- Integration role: targets use these classes when writing GlobalISel patterns or when enabling imported SelectionDAG patterns that need complex operand matchers or custom renderers.
- Risks: both matcher and renderer hooks are stringly-typed C++ entry points, so mismatched signatures are a backend integration hazard.
- Study notes: this file defines only the GlobalISel-specific extension points. It is most useful when read together with the importer compatibility file and target pattern definitions.
