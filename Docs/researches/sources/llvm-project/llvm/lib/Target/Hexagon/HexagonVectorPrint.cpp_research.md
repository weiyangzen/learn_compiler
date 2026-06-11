# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVectorPrint.cpp

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVectorPrint.cpp`
Defines a `MachineFunctionPass` that injects pseudo vector/predicate dump instructions as `INLINEASM` `.long 0x1dffe0XX` markers for simulator-only tracing, optionally limited by `trace-hex-vector-stores-only`. Important helpers are `isVecReg`, `getInstrVecReg`, `getStringReg`, and `addAsmInstr`; it depends on Hexagon register enums plus machine IR classes and integrates late in codegen as debug instrumentation. Risk: `isVecReg` accepts `WR0..WR15`, but emission only handles `V`, `W`, and `Q`, so a `WR` path would fall into `llvm_unreachable`.
