# Research: sources/llvm-project/llvm/lib/AsmParser/CMakeLists.txt

Source group: `group-006263-967d2b541f9c`
Grouped report: `Docs/researches/groups/group-006263-967d2b541f9c_research.md`

## `sources/llvm-project/llvm/lib/AsmParser/CMakeLists.txt`
- Purpose: defines the `LLVMAsmParser` component library build for the LLVM IR assembly parser.
- Important configuration:
  - Sources: `AsmParserContext.cpp`, `LLLexer.cpp`, `LLParser.cpp`, `Parser.cpp`.
  - `ADDITIONAL_HEADER_DIRS` exposes `${LLVM_MAIN_INCLUDE_DIR}/llvm/ASMParser`.
  - `DEPENDS intrinsics_gen` means generated intrinsic metadata must exist before this target builds.
  - `LINK_COMPONENTS` declares `BinaryFormat`, `Core`, `Support`, and `TargetParser`.
- Dependencies: this library is built with LLVM’s `add_llvm_component_library` CMake macro and participates in LLVM’s component-link model rather than ad hoc target wiring.
- Integration role: this is the aggregation point showing that the lexer, parser, and context support ship as one library component.
- Risks:
  - Build coupling to `intrinsics_gen` means parser code can depend on generated IR/intrinsic definitions.
  - Component link lists must stay aligned with implementation includes/usages; mismatches tend to surface as LLVM component link failures.
- Study notes: use this file as the module boundary map first; it identifies the core implementation files worth reading in order.
