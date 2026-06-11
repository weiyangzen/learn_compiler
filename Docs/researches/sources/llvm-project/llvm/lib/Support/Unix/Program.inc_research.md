# Research: sources/llvm-project/llvm/lib/Support/Unix/Program.inc

Source group: `group-006391-1cfcfd1bd261`
Grouped report: `Docs/researches/groups/group-006391-1cfcfd1bd261_research.md`

## `sources/llvm-project/llvm/lib/Support/Unix/Program.inc`
- Purpose: Unix process-spawning and waiting implementation, plus executable lookup, stdio mode conversion, encoded file writing, and command-line size checks.
- Important symbols/config: `findProgramByName`, `Execute`, `Wait`, `RedirectIO`, `RedirectIO_PS`, `SetMemoryLimits`, `commandLineFitsWithinSystemLimits`, `HAVE_POSIX_SPAWN`, `USE_NSGETENVIRON`.
- Dependencies: `fork/execve/execv`, `posix_spawn`, `wait4/waitid`, `alarm/sigaction`, `setrlimit`, environment handling, LLVM `ProcessInfo`, `ProcessStatistics`, `StringSaver`.
- Integration role: the core Unix engine behind `llvm::sys::Program` for launching subprocesses with optional env/redirects/timeouts.
- Risks: timeout handling uses `SIGALRM`, with a comment noting delivery may hit another thread; fork path mutates stdio and memory limits in child only; detached mode disables `posix_spawn`; `Wait` mixes polling/timeouts/signals and has race caveats in comments.
- Study note: fast path is `posix_spawn` when possible; fallback to `fork/exec` is used when limits or detaching require child-side setup.
