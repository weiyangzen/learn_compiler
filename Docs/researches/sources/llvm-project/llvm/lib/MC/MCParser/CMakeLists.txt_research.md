# Research: sources/llvm-project/llvm/lib/MC/MCParser/CMakeLists.txt

Source group: `group-006359-aa2ad153e662`
Grouped report: `Docs/researches/groups/group-006359-aa2ad153e662_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/CMakeLists.txt`

Build definition for the `LLVMMCParser` component library. It assembles the generic parser plus object-format and dialect extensions into a single LLVM library.

Important configuration:
- Sources include the generic engine (`AsmLexer.cpp`, `AsmParser.cpp`, `MCAsmParser.cpp`, `MCTargetAsmParser.cpp`) and format/dialect extensions (`COFFAsmParser.cpp`, `COFFMasmParser.cpp`, `DarwinAsmParser.cpp`, `ELFAsmParser.cpp`, `WasmAsmParser.cpp`, `XCOFFAsmParser.cpp`, `GOFFAsmParser.cpp`, `LFIAsmParser.cpp`, `MasmParser.cpp`).
- `ADDITIONAL_HEADER_DIRS` exposes `llvm/MC/MCParser`.
- `LINK_COMPONENTS` are `MC`, `Support`, and `TargetParser`, which matches the code’s dependence on MC infrastructure, diagnostics/utilities, and triple/target parsing.

Integration role:
- This file defines the compilation unit boundary for MC parser infrastructure. Adding a new parser extension requires source registration here or it will not be built into `LLVMMCParser`.

Risks and study notes:
- Missing a parser source here produces link/build omissions rather than local compile errors in the source file itself.
- The source list is a useful map of parser specialization layers: generic core, platform extensions, and MASM/LFI dialects.
