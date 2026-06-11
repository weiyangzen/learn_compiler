# Research: sources/llvm-project/llvm/include/llvm/TableGen/TableGenBackend.h

Source group: `group-006239-c3a2f5cdc8ff`
Grouped report: `Docs/researches/groups/group-006239-c3a2f5cdc8ff_research.md`

## `sources/llvm-project/llvm/include/llvm/TableGen/TableGenBackend.h`
- Purpose: shared backend-registration and output utilities for TableGen emitters.
- Important symbols:
  - `TableGen::Emitter::FnT` is a tagged callback holder for either single-file or multi-file generators.
  - `Opt` registers a command-line backend option with a callback and description; `ByDefault` marks the fallback backend.
  - `OptClass<EmitterC>` adapts an emitter with `EmitterC(RK).run(OS)` into a registered option returning one output file.
  - `MultiFileOptClass<EmitterC>` adapts emitters that return `TableGenOutputFiles`.
  - `ApplyCallback` dispatches whichever registered backend option was selected.
  - `emitSourceFileHeader` writes standard LLVM-style generated-file headers.
- Dependencies/configuration: depends on `Main.h` for `TableGenOutputFiles`, plus `Record.h` and stream utilities.
- Integration role: this is the extension point for adding new `llvm-tblgen` backends and a convenience layer for standard emitter patterns.
- Risks:
  - `FnT` can hold either callback flavor; consumers must populate the correct arm.
  - `OptClass` materializes output through `raw_string_ostream`, so large outputs accumulate in memory before returning.
  - The comment notes single or multiple outputs; backend authors must match option behavior with driver expectations.
- Study notes: this file is about backend wiring, not record semantics. Start here when tracing how a `-gen-*` option hooks into an emitter implementation.
