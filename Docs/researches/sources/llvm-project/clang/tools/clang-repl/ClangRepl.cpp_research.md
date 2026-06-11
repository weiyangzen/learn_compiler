# Research: sources/llvm-project/clang/tools/clang-repl/ClangRepl.cpp

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-repl/ClangRepl.cpp`
Purpose: interactive Clang REPL and one-shot execution tool built on `clang::Interpreter`, with optional CUDA and out-of-process execution. Important symbols/config: hidden/offload options (`--cuda`, `--cuda-path`, `--offload-arch`), OOP executor options, `%help/%undo/%lib/%quit` command loop, `sanitizeOopArguments`, `getSlabAllocSize`, `ReplListCompleter`, and `checkDiagErrors`. Dependencies: Clang incremental compiler/interpreter APIs, ORC JIT, line editor, LLVM target initialization, optional CUDA runtime loading, and OOP executor support. Integration role: interactive frontend for incremental parsing/execution, code completion, plugin loading, and device-enabled sessions. Risks/study notes: OOP mode is Unix-only here; CUDA path assumes `libcudart.so`; multi-line handling preserves newlines only for preprocessor directives; LSan is disabled for sanitizer builds in this file.
