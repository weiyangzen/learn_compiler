# Research: sources/llvm-project/llvm/include/llvm/Support/Errno.h

Source group: `group-006233-90609669b769`
Grouped report: `Docs/researches/groups/group-006233-90609669b769_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Errno.h`
- Purpose: portable helpers around `errno`, especially thread-safe stringification and EINTR retry loops.
- Important symbols: `sys::StrError()`, `sys::StrError(int)`, and `RetryAfterSignal(Fail, F, Args...)`.
- Dependencies/integration: uses `<cerrno>` and `Compiler.h`; the retry template is generic over C APIs that return a distinguished failure sentinel and set `errno`.
- Risks/study notes: `RetryAfterSignal` resets `errno` before each attempt and retries only on `Res == Fail && errno == EINTR`; it is inappropriate for APIs where the failure sentinel is also a valid result or where `errno` is not authoritative.
