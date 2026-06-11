# Research: sources/llvm-project/clang/test/Analysis/Inputs/virtualcall-system-header.h

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/virtualcall-system-header.h`
System-header virtual-call fixture. `SysBase` has pure virtual `shutdown`, `SysService` overrides it, and its destructor calls `shutdown()` with `// no-warning`. Tests use this to confirm virtual-call-in-destructor diagnostics are suppressed or treated differently in system headers.
