# Research: sources/llvm-project/clang/test/CodeGenCXX/externc-used-not-replaced.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/externc-used-not-replaced.cpp`

- Purpose: ensures a `used` variable declared inside `extern "C"` on Windows is emitted as the real internal symbol, not replaced away by aliasing.
- Important symbols/config: `extern "C" { const char a __attribute__((used)){}; }`.
- Dependencies/integration: checks `@llvm.used` integration with C-linkage globals on COFF/Windows.
- Risks/study notes: extremely targeted regression; the important part is preserving liveness metadata on the actual symbol.
