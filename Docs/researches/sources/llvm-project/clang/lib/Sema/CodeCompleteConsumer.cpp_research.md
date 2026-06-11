# Research: sources/llvm-project/clang/lib/Sema/CodeCompleteConsumer.cpp

Source group: `group-004960-3304d3d994b2`
Grouped report: `Docs/researches/groups/group-004960-3304d3d994b2_research.md`

## `sources/llvm-project/clang/lib/Sema/CodeCompleteConsumer.cpp`
- Purpose: implementation of code-completion context/result formatting, storage, ordering, and a printing consumer used by Clang’s completion interfaces.
- Important symbols:
  - `CodeCompletionContext::wantConstructorResults()` and `getCompletionKindString(...)`: policy and naming for completion contexts.
  - `CodeCompletionString::Chunk` helpers and `CodeCompletionString` methods (`getAsString`, `getTypedText`, `getAllTypedText`): encode completion snippets/chunks.
  - `CodeCompletionAllocator::CopyString`, `CodeCompletionTUInfo::getParentName`, `CodeCompletionBuilder`: arena-backed construction and parent-context caching.
  - `CodeCompleteConsumer::OverloadCandidate` accessors: normalize functions, templates, aggregates, and proto-type-loc overloads into a common parameter view.
  - `PrintingCodeCompleteConsumer::ProcessCodeCompleteResults` / `ProcessOverloadCandidates`: textual output including fix-it ranges.
  - `CodeCompletionResult::computeCursorKindAndAvailability`, `getOrderedName`, and `operator<`: availability mapping and deterministic ordering.
- Dependencies and configuration:
  - Uses libclang cursor/availability enums from `clang-c/Index.h`, AST decl/type metadata, preprocessor filter text, and lexer token-length measurement for fix-its.
  - Sorting is stable and name-based, with case-insensitive then case-sensitive comparison.
- Integration role:
  - Converts sema-produced completion candidates into user-facing strings and metadata.
  - Bridges internal Clang AST objects to libclang-style cursor/availability concepts.
  - `PrintingCodeCompleteConsumer` appears tailored for command-line / testing output, preserving older overload display conventions.
- Risks / tricky behavior:
  - Memory layout of `CodeCompletionString` is manually packed after the object; changes must preserve allocation/construction assumptions.
  - Parent-name caching uses an empty `StringRef` with non-null data as a sentinel, which is subtle.
  - Completion ordering depends on synthesized names for selectors and special declarations; regressions here affect UX and tests.
  - Fix-it output depends on source decomposition and token-length adjustment, so macro/token edge cases can be delicate.
- Study notes:
  - Read `CodeCompletionString::Chunk` and `CodeCompletionBuilder` together; they define the completion snippet model.
  - `OverloadCandidate` is the key normalization layer if you need to understand overload help formatting.
  - `PrintingCodeCompleteConsumer` is useful for seeing what information Sema expects downstream consumers to expose.
