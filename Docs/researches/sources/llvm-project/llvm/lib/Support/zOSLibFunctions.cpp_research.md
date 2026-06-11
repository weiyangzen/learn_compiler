# Research: sources/llvm-project/llvm/lib/Support/zOSLibFunctions.cpp

Source group: `group-006395-d9a58b18f17a`
Grouped report: `Docs/researches/groups/group-006395-d9a58b18f17a_research.md`

## `sources/llvm-project/llvm/lib/Support/zOSLibFunctions.cpp`
- Purpose: z/OS-only compatibility implementations for libc functionality missing in z/OS Unix System Services.
- Important symbols: `signalName[]`, `strsignal(int)`, and `strnlen(const char *, size_t)`, all compiled only under `__MVS__`.
- Dependencies: `<stdio.h>`, `<string.h>`, `<sys/resource.h>`, `<sys/wait.h>`.
- Integration role: fills platform gaps so the rest of LLVM can use these common APIs on z/OS without scattering platform conditionals elsewhere.
- Risks/study notes: `strsignal` uses a static mutable buffer for unknown signals, so it is not thread-safe in that path. The indexed lookup assumes signal numbers map to the hardcoded table layout shown here.
