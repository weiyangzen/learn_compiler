# Research: sources/llvm-project/clang/lib/Parse/ParsePragma.cpp

Source group: `group-004956-ae9794cb4149`
Grouped report: `Docs/researches/groups/group-004956-ae9794cb4149_research.md`

## `sources/llvm-project/clang/lib/Parse/ParsePragma.cpp`
- Purpose: central pragma parsing layer for Clang’s parser. It registers language/target-specific `PragmaHandler`s with the `Preprocessor`, rewrites recognized pragmas into annotation tokens, and later consumes those annotations in `Parser::HandlePragma*` methods to update semantic state through `Sema`.
- Important symbols/configuration:
  - `Parser::initializePragmaHandlers()` / `resetPragmaHandlers()` install and uninstall handlers based on `LangOpts` and target triple gates such as `OpenCL`, `OpenMP`, `OpenACC`, `MicrosoftExt`, `CUDA`, `ZOSExt`, and RISCV target checks.
  - Many small `PragmaHandler` subclasses parse specific syntaxes (`pack`, `visibility`, `clang section`, `float_control`, `clang attribute`, loop/unroll hints, OpenCL extension, MS pragmas, CUDA host/device, RISCV intrinsics).
  - Annotation-token bridge is the dominant pattern: handlers allocate tokens / payloads via `PP.getPreprocessorAllocator()`, set `tok::annot_pragma_*`, then `PP.EnterTokenStream(...)`.
  - Parser-side consumers (`HandlePragmaPack`, `HandlePragmaFPContract`, `HandlePragmaAttribute`, `HandlePragmaOpenCLExtension`, etc.) unpack payloads and call `Actions.ActOnPragma*`.
  - `PragmaAttributeInfo`, `TokFPAnnotValue`, `PragmaLoopHintInfo`, and bit-packed integer payloads encode deferred pragma semantics.
- Dependencies:
  - Heavy coupling to `Preprocessor`, `Token`, `Parser`, `Sema`, `LangOptions`, `TargetInfo`, `ASTContext`, and diagnostics.
  - OpenMP/OpenACC/CUDA/RISCV/OpenCL handling depends on feature-specific Sema entry points and token kinds defined elsewhere.
- Integration role:
  - This file is the parser-facing boundary between raw `#pragma` text and semantically meaningful parser events.
  - `ParseStmt.cpp` later handles many of these annotation tokens at statement / compound-statement boundaries; file-scope pragmas are also consumed via parser handlers here.
  - MS/zOS handlers use token reinjection to reparse pragma bodies with normal parser routines instead of bespoke parsing.
- Risks:
  - Large conditional matrix across language modes and targets; regressions can be very mode-specific.
  - Multiple ownership/lifetime paths for annotation payloads and reinjected token arrays; easy to break if token-stream assumptions change.
  - Several payloads are encoded with `reinterpret_cast<void *>` and bit packing; this is compact but brittle.
  - Scope-sensitive pragmas (`fp`, `fenv_access`, `float_control`, loop hints, attribute push/pop) depend on correct consumption timing across file / compound / statement scopes.
  - `ParsePragmaAttribute` recovery is complex and diagnostic-heavy; attribute subject matching is a likely maintenance hotspot.
- Study notes:
  - Read it as two halves: preprocessor handlers produce `annot_pragma_*`; parser handlers consume them and call `Sema`.
  - Track one feature end-to-end, such as `#pragma pack` or `#pragma clang attribute`, to understand the general design.
  - Cross-reference `Actions.ActOnPragma*` implementations and statement-level consumers in `ParseStmt.cpp`.
