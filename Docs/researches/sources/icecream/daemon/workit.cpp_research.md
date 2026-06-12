# Research: sources/icecream/daemon/workit.cpp

## Purpose
This file runs the actual compiler process for a remote compile job. It translates a `CompileJob` into compiler argv, pumps preprocessed source from the client into compiler stdin, captures stdout/stderr, enforces memory limits, classifies failures, and fills per-job execution statistics.

## Important APIs/Data Structures
- `work_it(...)`: main exported worker routine.
- `death_pipe` plus `theSigCHLDHandler()`: self-pipe mechanism used to learn when the compiler child exits without racing buffered output handling.
- `error_client()`: forwards protocol-visible status text for newer clients.
- Pipe sets used by `work_it()`:
  - `sock_in`: compiler stdin.
  - `sock_out`: compiler stdout.
  - `sock_err`: compiler stderr.
  - `main_sock`: startup-failure notification from post-fork pre-exec code.
- Job-stat output array indexed by `JobStatistics::job_stat_fields`.

## Control Flow
1. `work_it()` clears previous result text, derives the non-local compiler flags from the `CompileJob`, and amends them for older protocol versions or DWARF-fission compatibility.
2. It sets up multiple pipes, marks compiler stdin as nonblocking, installs `SIGPIPE` and `SIGCHLD` handlers, and forks.
3. The child branch:
   - resets `PATH` to `/usr/bin`,
   - refuses to run as UID/GID 0,
   - applies `RLIMIT_AS` unless sanitizers are detected,
   - builds argv for gcc/clang based on language, compiler name, debug-path adjustments, and GC tuning heuristics,
   - wires stdin/stdout/stderr to the prepared pipes,
   - `execv()`s the compiler and writes a byte on `main_sock` if startup fails.
4. The parent verifies compiler startup via `main_sock`, then enters a `poll()` loop that multiplexes:
   - file chunks arriving from the client,
   - writable stdin toward the compiler,
   - readable compiler stdout/stderr,
   - compiler death notifications after all client input has been received.
5. When the compiler exits, the parent collects `wait4()` resource usage, classifies OOM or disk-space failures heuristically, records timing and page-fault stats, and returns a status code to the caller.

## Dependencies
- Internal modules:
  - `workit.h`, `tempfile.h`, `exitcode.h`, `logging.h`, `pipes.h`, `comm.h`, `platform.h`, `util.h`.
  - `CompileJob`, `CompileResultMsg`, `MsgChannel`, and protocol-version macros from Icecream services.
- System facilities:
  - `fork`, `execv`, `poll`, `wait4`, `setrlimit`, `dup2`, `sigaction`.
  - filesystem-space checks via `statfs` when available.

## Integration Points
- Called from `serve.cpp` after environment setup and output path preparation.
- Consumes the preprocessed source stream from the client-side protocol as `FILE_CHUNK` and `END` messages.
- Produces stdout/stderr text plus exit status into `CompileResultMsg`, and fills the stats array that `serve.cpp` sends back to the daemon parent.

## Risks
- The polling loop mixes transport, process, and protocol state; subtle ordering mistakes can truncate client input, lose stderr, or mis-handle early compiler exit.
- Compiler argument construction is version-sensitive and compiler-sensitive; new frontends or flags can require manual updates to this file.
- OOM and disk-space detection are heuristic string/memory checks rather than exact diagnostics, so some failures may be misclassified.
- Startup uses raw `strdup()` and manual argv sizing; argument-count drift can introduce latent overflow/assert issues if flags are added without updating `argc`.

## Test/Build Signals
- This file is central to remote compilation correctness and is exercised by any end-to-end compile test.
- Important runtime signals include:
  - startup failure via `main_sock`,
  - captured `stdout`/`stderr`,
  - populated `JobStatistics` timing and byte counters,
  - correct detection of client cancellation, timeouts, and compiler crashes.
- Build-time support for `RLIMIT_AS`, `statfs`, and sanitizer detection changes behavior and should be covered by platform-specific tests.
