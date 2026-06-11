# Research: sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/ittnotify_config.h

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/ittnotify_config.h`
- Purpose: platform/configuration header for the bundled Intel ITT/JIT profiling C implementation.
- Important symbols/configuration: OS/platform/arch macros (`ITT_OS_*`, `ITT_PLATFORM_*`, `ITT_ARCH_*`), calling convention macros (`CDECL`, `STDCALL`, `ITTAPI`), low-level loader/mutex/thread helpers, `__itt_global`, thread/domain/string allocation macros, and build/version constants.
- Dependencies: system headers vary by platform (`windows.h`, `pthread.h`, `dlfcn.h`, `wchar.h`, etc.); includes `ittnotify_types.h`.
- Integration role: normalizes portability details for `jitprofiling.c` and the vendored `ittnotify_static.c`.
- Risks: this is low-level compatibility code with custom atomics, mutex init macros, alias tricks, and platform branching; changes can easily break ABI or portability. The file explicitly preserves upstream style, so local cleanup is discouraged.
- Study notes: treat it as vendored support code. Focus on macro contracts and data structures rather than LLVM coding conventions.
