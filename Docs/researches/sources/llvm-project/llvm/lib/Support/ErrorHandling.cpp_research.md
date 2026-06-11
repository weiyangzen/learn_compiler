# Research: sources/llvm-project/llvm/lib/Support/ErrorHandling.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/ErrorHandling.cpp`
- Purpose/integration: process-level fatal/OOM reporting infrastructure, callback registration, `llvm_unreachable`, and Windows error-code mapping.
- Key symbols/deps/risks/study notes: global fatal and bad-alloc handlers are protected by optional mutexes under `LLVM_ENABLE_THREADS`; `report_fatal_error()` snapshots the handler without holding the lock, writes directly to fd `2` via `write_retry()`, runs interrupt handlers, then aborts or exits. Windows-only `mapLastWindowsError()`/`mapWindowsError()` translate Win32 and Winsock codes into `llvm::errc`; main risks are async-safety/minimal-allocation constraints in fatal paths and platform-specific behavior under exceptions vs no-exceptions.
