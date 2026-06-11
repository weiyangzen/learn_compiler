# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonInstPrinter.h

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonInstPrinter.h`
Declares the Hexagon `MCInstPrinter` specialization and documents the bundle/duplex textual format contract. The notable implementation detail exposed here is the private mutable `HasExtender` flag, which explains why printing behavior depends on prior instructions within the same packet.
