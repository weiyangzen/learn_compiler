# Research: sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/jitprofiling.h

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/jitprofiling.h`
Declares the Intel VTune JIT profiling ABI used to report JITed method lifecycle events. Key pieces are `iJIT_JVM_EVENT`, `iJIT_ModeFlags`, `iJIT_Method_Load`, and exported C ABI functions like `iJIT_NotifyEvent`, `iJIT_IsProfilingActive`, and `iJIT_GetNewMethodID`; `CDECL`/`JITAPI` preserve cross-platform calling conventions. Integration role is purely interface-level: a JIT can populate method metadata, source/line tables, and load addresses for tooling. Risks/study notes: this is ABI-sensitive shared vendor code, uses raw pointers / exact struct layouts, and comments explicitly warn against restyling because upstream synchronization matters.
