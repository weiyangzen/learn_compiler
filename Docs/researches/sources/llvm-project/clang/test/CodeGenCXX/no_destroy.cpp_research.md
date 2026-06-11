# Research: sources/llvm-project/clang/test/CodeGenCXX/no_destroy.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/no_destroy.cpp`
Purpose: checks `[[clang::no_destroy]]` suppresses atexit/tlv-atexit registration for globals, statics, and TLS objects while still allowing constructor cleanup on exception during initialization; `[[clang::always_destroy]]` forces normal destruction. Important symbols are `nt1`–`nt4`, arrays of `NonTrivial3`, and functions `f/g/h/i`. Dependencies/integration: Darwin destruction registration APIs and exception-enabled/disabled variants. Risks/study notes: key distinction is “no registered destruction” versus “still run cleanup if construction itself fails”.
