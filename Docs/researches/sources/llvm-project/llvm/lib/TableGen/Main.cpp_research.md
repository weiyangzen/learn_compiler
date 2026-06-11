# Research: sources/llvm-project/llvm/lib/TableGen/Main.cpp

Source group: `group-006395-d9a58b18f17a`
Grouped report: `Docs/researches/groups/group-006395-d9a58b18f17a_research.md`

## `sources/llvm-project/llvm/lib/TableGen/Main.cpp`
- Purpose: top-level driver for TableGen execution: parse CLI flags, read input, parse records, invoke a backend, write outputs, and optionally emit depfiles/timing.
- Important configuration/flags: `-o`, `-d`, positional input, `-I`, `-D`, `-write-if-changed`, `-time-phases`, `-long-string-literals`, `-no-warn-on-unused-template-args`.
- Important symbols: `TableGenMain` overloads, `createDependencyFile`, `WriteOutput`, and `reportError`. `TableGenOutputFiles` supports a main file plus additional split outputs.
- Dependencies: `TGParser`, global `SrcMgr`/`ErrorsPrinted`, `MemoryBuffer`, filesystem/path utilities, virtual FS, `ToolOutputFile`, and `TGTimer`.
- Integration role: reusable library entry point for tblgen-like tools; it parses once into `RecordKeeper`, then either uses callback registration (`TableGen::Emitter::ApplyCallback`) or the passed `MainFn`.
- Risks/study notes: depfile emission intentionally happens even when output content is unchanged, to satisfy Ninja/CMake behavior. Output files are only `.keep()`’d if `ErrorsPrinted == 0`, so backends that report nonfatal errors still suppress file replacement.
