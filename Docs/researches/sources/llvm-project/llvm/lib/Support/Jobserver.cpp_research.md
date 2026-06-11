# Research: sources/llvm-project/llvm/lib/Support/Jobserver.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/Jobserver.cpp`
- Purpose/integration: singleton client bootstrap for GNU make-style jobserver coordination across LLVM processes.
- Key symbols/deps/risks/study notes: `parseNativeMakeFlags()` scans `MAKEFLAGS` for `--jobserver-auth=` / `--jobserver-fds=`, distinguishes POSIX pipe/FIFO vs Windows semaphore modes, validates platform compatibility, and returns `JobserverConfig`; `JobserverClient::getInstance()` uses `std::call_once` to lazily construct `JobserverClientImpl` from platform-specific `.inc` code and prints warnings on failure. Study the singleton/testing behavior: `resetForTesting()` destroys the global and reconstructs the `once_flag` in place, which is subtle but intentional.
