# Research: sources/llvm-project/llvm/include/llvm-c/DisassemblerTypes.h

Source group: `group-006148-a3a94e61d366`
Grouped report: `Docs/researches/groups/group-006148-a3a94e61d366_research.md`

## `sources/llvm-project/llvm/include/llvm-c/DisassemblerTypes.h`
- Purpose: shared type and callback definitions for the disassembler C API, especially symbolic operand/reference handling.
- Important symbols/configuration: opaque `LLVMDisasmContextRef`; callback typedefs `LLVMOpInfoCallback` and `LLVMSymbolLookupCallback`; relocation-expression carrier structs `LLVMOpInfoSymbol1` and `LLVMOpInfo1`.
- Target/protocol constants: defines variant-kind constants for generic, ARM, and ARM64 symbolic formatting, plus input/output reference-type constants for branches, PC-relative loads, ARM64 instruction forms, stubs, literal-pool references, ObjC references, and demangled C++ names.
- Dependencies: includes `llvm-c/DataTypes.h` and `<stddef.h>`/`<cstddef>` for portable integer and size types.
- Integration role: this is the ABI contract between LLVM’s disassembler and host tooling that wants richer symbolic annotations than plain mnemonic decoding.
- Risks: comments make clear that callback payload meaning is target- and `TagType`-specific; wrong interpretation of `VariantKind`, `ReferenceType`, or `TagBuf` layout will produce subtly incorrect symbolic output.
- Study notes: the most important concept is the split between operand-level symbolic recovery (`LLVMOpInfoCallback`) and broader address-to-symbol lookup (`LLVMSymbolLookupCallback`); `LLVMOpInfo1` models the common `AddSymbol - SubtractSymbol + Offset` relocation form.
