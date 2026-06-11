# Research: sources/llvm-project/clang/test/Driver/darwin-sanitizer-ld.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-sanitizer-ld.c`
Purpose: validates Darwin sanitizer link flags and runtime dylib selection across macOS, iOS/tvOS/watchOS, simulators, and Mac Catalyst. Important checks are absence of stdlib injection, runtime dylib basename, and rpaths. Role: sanitizer runtime linking contract. Risk: per-platform runtime naming and rpath policies are ABI-sensitive.
