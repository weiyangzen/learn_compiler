# Research: sources/llvm-project/llvm/include/llvm/Support/ExitCodes.h

Source group: `group-006233-90609669b769`
Grouped report: `Docs/researches/groups/group-006233-90609669b769_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ExitCodes.h`
- Purpose: normalizes availability of `EX_IOERR` for `exit()` handling across platforms.
- Important symbols: conditional inclusion of `<sysexits.h>` or fallback `#define EX_IOERR 74` for z/OS and Windows.
- Dependencies/integration: keyed off `llvm-config.h` feature macros like `HAVE_SYSEXITS_H` and `LLVM_ON_UNIX`; used by tools that want BSD-style broken-pipe exit behavior.
- Risks/study notes: on Unix without `sysexits.h`, this intentionally hard-errors at compile time; the surface area is deliberately tiny.
