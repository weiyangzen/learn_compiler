# Research: sources/icecream/client/util.cpp

## Purpose
This utility file provides shared client-side support for descriptor hygiene, SIGPIPE policy, host-slot locking, output colorization decisions, caret-diagnostic workarounds, symlink resolution, and current-working-directory lookup. It underpins both local and remote compilation flows.

## Important APIs/Data Structures
Important functions include `set_cloexec_flag()`, `dcc_ignore_sigpipe()`, `dcc_lock_host()`, `dcc_unlock()`, `color_output_possible()`, `compiler_has_color_output()`, `colorify_wanted()`, `colorify_output()`, `ignore_unverified()`, `output_needs_workaround()`, `resolve_link()`, and `get_cwd()`. Lock ownership is tracked in the static `lock_fd`, and multi-slot local scheduling is implemented by choosing among per-user lockfiles under `/tmp/.icecream-<user>/local_lock*`.

## Control Flow
The locking path creates a per-user directory, probes up to `ncpus` lock slots in a pseudo-random order derived from `getpid()`, and falls back to blocking on one selected slot if all are busy. Diagnostic helpers then decide whether the real compiler already supports color, whether Icecream should colorize stderr after the fact, and whether GCC caret output should force local recompilation if remote output references unavailable source files; smaller helpers wrap `readlink()` and a dynamically sized `getcwd()` loop.

## Dependencies
This file depends on `client.h`, `exitcode.h`, `job.h`, `logging.h`, `ncpus.h`, and `util.h`. It also uses system locking APIs (`fcntl`, `flock`, or `lockf` depending on configure results), process/user APIs, and terminal checks such as `isatty(2)`.

## Integration Points
Both `local.cpp` and `remote.cpp` use the locking API to serialize work against local CPU capacity. `main.cpp` uses `get_cwd()`, `local.cpp` and `remote.cpp` use color/caret policy, and the recursion/path logic in the client depends on `resolve_link()` to tell real compilers apart from masquerade symlinks.

## Risks
Locking correctness depends on filesystem semantics under `/tmp`, which can be surprising on unusual filesystems or shared environments. The color and caret heuristics are intentionally policy-heavy and compiler-version-sensitive, so they can drift as GCC/Clang behavior changes and may unexpectedly force local fallbacks or suppress desired output formatting.

## Test/Build Signals
Runtime trace and warning logs cover lock acquisition failures, SIGPIPE configuration failures, and descriptor-close errors. Several code paths are compile-time gated by `HAVE_FLOCK`, `HAVE_LOCKF`, `HAVE_GCC_COLOR_DIAGNOSTICS`, and `HAVE_GCC_SHOW_CARET`, so configure results materially change behavior here.
