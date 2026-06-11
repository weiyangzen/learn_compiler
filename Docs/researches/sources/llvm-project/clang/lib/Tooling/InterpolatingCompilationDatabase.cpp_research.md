# Research: sources/llvm-project/clang/lib/Tooling/InterpolatingCompilationDatabase.cpp

Source group: `group-005008-b084b5d89042`
Grouped report: `Docs/researches/groups/group-005008-b084b5d89042_research.md`

## `sources/llvm-project/clang/lib/Tooling/InterpolatingCompilationDatabase.cpp`

- Purpose: wraps a `CompilationDatabase` and heuristically synthesizes compile commands for missing files, especially headers and new files.
- Important symbols: `matchingPrefix`, `guessType`, `foldType`, `typesSameStandardFamily`, `TransferableCommand`, `FileIndex`, `InterpolatingCompilationDatabase`, `inferMissingCompileCommands`, `transferCompileCommand`.
- Core logic: `TransferableCommand` strips file-specific flags (`input`, `-o`, CL output flags), records language/standard from `-x` and `-std`, and re-emits a command for a new filename; `FileIndex` scores candidate proxy files by stem match, directory component overlap, full-path prefix, and preferred language.
- Dependencies: clang driver type/lang-standard APIs, LLVM option parsing, path utilities, `CompilationDatabase`. It explicitly understands both clang and clang-cl spellings, including `/std:clatest` and `/std:c++latest`.
- Integration role: sits in the tooling compilation DB pipeline so tools still get usable commands when `getCompileCommands()` misses a file but `getAllFiles()` is populated.
- Risks: heuristics can choose semantically wrong proxies; comments note duplicated “single source of truth” issues for clang-cl latest-standard mappings; if language families differ, `-x`/`-std` may be dropped, which can still be wrong for edge cases.
- Study notes: the most important behavior is candidate scoring in `FileIndex::scoreCandidates/pickWinner` and the argument filtering/re-emission rules in `TransferableCommand::transferTo`.
