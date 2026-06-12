# Research: sources/llvm-project/clang-tools-extra/clang-doc/tool/ClangDocMain.cpp

## Purpose
Implements the `clang-doc` command-line tool: parse options, run mapping over translation units, reduce bitcode by USR, build the index, generate documentation, copy resources, and optionally emit time traces.

## Important APIs/Data Structures
Important pieces include command-line options, `getFormatString`, asset discovery helpers, `sortUsrToInfo`, `handleMappingFailures`, `createDirectories`, `ClangDocContext`, `tooling::Executor`, `ClangDocBitcodeReader`, `mergeSingleInfo`, `Generator::addInfoToIndex`, and generator registry lookup.

## Control Flow
`main` creates an executor, finds the requested generator, configures diagnostics and comment parsing, creates a `ClangDocContext`, registers default assets for HTML/MD mustache, executes the mapper, groups bitcode results by hashed USR, reduces each group in a thread pool with per-thread arenas, adds reduced infos to the global index, sorts scope children, creates the output directory, generates docs/resources, and writes trace JSON if requested.

## Dependencies
Depends on clang-doc core/support, Clang diagnostics/frontend/tooling/all-TUs execution, LLVM command-line, filesystem, threading, mutex, path, process, signals, and time profiler APIs.

## Integration Points
This is the orchestration point for `Serialize.cpp`, bitcode reader/writer formats, `Representation.cpp` merge semantics, generator plugins, installed assets, and Clang tooling executors.

## Risks
Threaded reduction depends on `PersistentArena` thread-local lifetime and mutex-protected shared maps/indexes. `IgnoreMappingFailures` defaults to true, so mapping errors can become warnings. Asset path fallback assumes install layout near the executable. The output message contains a spelling typo, but behavior is unaffected.

## Test/Build Signals
End-to-end tests should run multiple formats, public-only filtering, custom assets, source links, all-TUs execution, mapping failures, and `-ftime-trace`. Build verifies all linked clang and LLVM components plus asset copy target.
