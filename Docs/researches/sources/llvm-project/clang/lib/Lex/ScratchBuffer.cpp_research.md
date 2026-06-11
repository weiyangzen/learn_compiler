# Research: sources/llvm-project/clang/lib/Lex/ScratchBuffer.cpp

Source group: `group-004949-6f617d5897ff`
Grouped report: `Docs/researches/groups/group-004949-6f617d5897ff_research.md`

## `sources/llvm-project/clang/lib/Lex/ScratchBuffer.cpp`
Purpose: allocator for synthetic token text stored in temporary memory buffers and given stable `SourceLocation`s.

- Important symbols/configuration:
  - `ScratchBufSize` fixed at 4060 bytes per default chunk.
  - `ScratchBuffer::getToken` inserts a leading newline, copies token bytes, NUL-terminates them, and returns a location inside the scratch file buffer.
  - `AllocScratchBuffer` allocates a new writable memory buffer, registers it as a `FileID`, and zero-initializes it for deterministic PCH dumping.
- Dependencies:
  - Uses `SourceManager` and LLVM `WritableMemoryBuffer`.
- Integration role:
  - Backing store for synthetic spellings emitted by the preprocessor, such as builtin macro expansions and synthesized header-name/module tokens.
  - The leading newline and separate NUL-terminated storage make relexing and diagnostics behave like each scratch token lives on its own virtual line.
- Risks:
  - Reusing the current scratch buffer invalidates cached line-offset data, so `getToken` clears `SourceLineCache`; stale cache use would corrupt diagnostics/line mapping.
  - Large requests bypass the default chunk size; callers relying on locality or chunk count should not assume fixed-size pages.
- Study notes:
  - This file is simple but critical: many synthetic-token locations throughout `Preprocessor.cpp` and `PPMacroExpansion.cpp` ultimately come from here.
  - The design optimizes for stable source locations and readable diagnostics more than raw allocation efficiency.
