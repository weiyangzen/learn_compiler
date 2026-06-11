# Research: sources/llvm-project/llvm/lib/Demangle/MicrosoftDemangle.cpp

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/Demangle/MicrosoftDemangle.cpp`
- Purpose: main parser for MSVC mangled names, building a demangle AST with `ms_demangle::*Node` types and exposing public entrypoints `llvm::microsoftDemangle` and `llvm::getArm64ECInsertionPointInMangledName`.
- Important symbols: `Demangler::parse`, `demangleType`, `demangleFunctionEncoding`, `demangleTemplateParameterList`, `demangleStringLiteral`, `demangleSpecialIntrinsic`; many helpers classify prefixes (`isPointerType`, `isFunctionType`, `consumeSpecialIntrinsicKind`) and decode compact encodings (`demangleNumber`, `demangleQualifiers`, `demangleCallingConvention`).
- Dependencies/configuration: intentionally standalone from the rest of LLVM except shared demangle support headers (`Demangle.h`, `DemangleConfig.h`, `Utility.h`, node definitions). Uses `ArenaAllocator` and `OutputBuffer` patterns from the demangle library.
- Integration role: converts raw symbol text into a tree consumed by node printers in `MicrosoftDemangleNodes.cpp`; also handles ABI-sensitive MSVC-specific constructs like RTTI names, thunks, local static guards, pointer auth qualifiers, and special table symbols.
- Risks: parsing is prefix-driven and mutates `std::string_view` aggressively, so malformed inputs rely on disciplined `Error` propagation; many paths use `DEMANGLE_UNREACHABLE` under assumptions from classifier helpers; several manglings are explicitly unsupported (`Typeof`, `UdtReturning`); string literal width inference is heuristic for truncated lossy encodings.
- Study notes: follow the pipeline as `parse -> special intrinsic or declarator -> encoded symbol/type`. Backreference handling (`Backrefs`) is central for names, function params, and templates. The file mixes syntax recognition with AST construction, while formatting is deferred to node classes.
