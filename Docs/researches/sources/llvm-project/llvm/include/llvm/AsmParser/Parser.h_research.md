# Research: sources/llvm-project/llvm/include/llvm/AsmParser/Parser.h

Source group: `group-006165-620dc1a005f1`
Grouped report: `Docs/researches/groups/group-006165-620dc1a005f1_research.md`

## `sources/llvm-project/llvm/include/llvm/AsmParser/Parser.h`
- Purpose: public API surface for parsing LLVM textual assembly, summary indexes, standalone constants/types, and partial expressions.
- Important symbols: `parseAssemblyFile`, `parseAssemblyString`, `parseAssembly`, `parseAssemblyInto`; `ParsedModuleAndIndex`; summary-index variants; `parseConstantValue`, `parseType`, `parseTypeAtBeginning`, `parseDIExpressionBodyAtBeginning`.
- Configuration: `DataLayoutCallbackTy` allows callers to override or rewrite datalayout strings during parsing; optional `SlotMapping` and `AsmParserContext` let callers preserve slot/source mappings.
- Dependencies: forward declarations for IR and diagnostics types; includes `AsmParserContext.h` and uses `function_ref` plus `std::optional<std::string>` callback semantics.
- Integration role: boundary between clients and `lib/AsmParser`; most consumers should enter here rather than instantiate `LLParser` directly.
- Risks: comments explicitly note parsing does not verify semantic validity; users must run the verifier separately. The `NoUpgradeDebugInfo` entry point is intentionally unsafe and only for `llvm-as` testing.
- Study notes: `parseAssemblyInto` is the lowest-level incremental interface; the rest are convenience wrappers around memory-buffer based parsing.
