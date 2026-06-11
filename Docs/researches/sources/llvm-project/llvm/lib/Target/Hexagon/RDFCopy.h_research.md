# Research: sources/llvm-project/llvm/lib/Target/Hexagon/RDFCopy.h

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/RDFCopy.h`
- Purpose: declares the RDF copy-propagation utility object.
- Important symbols: `EqualityMap`, `run`, `trace`, overridable `interpretAsCopy`, and private state maps `RDefMap`, `CopyMap`, `Copies`.
- Dependencies/integration: intended for reuse/customization by Hexagon passes operating on RDF graphs.
- Risks/study notes: the extension point is narrow: if a target wants to treat more opcodes as copies, it overrides `interpretAsCopy`.
