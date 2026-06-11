# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-thread-safe-statics.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-thread-safe-statics.cpp`
Purpose: tests MS-style thread-safe static local initialization, including `thread_local` locals, normal locals guarded by `_Init_thread_*`, cleanup/abort on EH, and branch-weight metadata. Important symbols are `f`, `g`, `h`, `g1`, the guard globals like `??__J...` and `?$TSS0...`, runtime hooks `_Init_thread_header/footer/abort`, `@__tlregdtor`, and `_Init_thread_epoch`. Integration role: this file specifies how Clang lowers C++11-safe local statics in MS compatibility mode with EH enabled; risk is split between TLS vs non-TLS guard protocols and exception cleanup correctness, and study should treat `f()` and `g()` as the minimal examples of the two guard mechanisms.
