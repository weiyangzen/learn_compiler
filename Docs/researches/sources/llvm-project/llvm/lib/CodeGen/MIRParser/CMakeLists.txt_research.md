# Research: sources/llvm-project/llvm/lib/CodeGen/MIRParser/CMakeLists.txt

Source group: `group-006287-6d672c74e40d`
Grouped report: `Docs/researches/groups/group-006287-6d672c74e40d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRParser/CMakeLists.txt`
Build definition for the `LLVMMIRParser` component library. It compiles `MILexer.cpp`, `MIParser.cpp`, and `MIRParser.cpp`, exports headers from `llvm/CodeGen/MIRParser`, depends on generated intrinsics (`intrinsics_gen`), and links against parser/codegen/core/MC/target support libraries.

Integration-wise this is the narrow build boundary for MIR parsing: lexer, instruction parser, and top-level MIR/YAML parser live together, while consumers rely on linked LLVM subsystems such as `AsmParser`, `CodeGen`, `MC`, and `Target`. Risk is mostly dependency churn: changes in target serialization, IR parsing, or MC metadata APIs can break this library even when MIRParser-local code is unchanged.
