# Research: sources/icecream/client/local.cpp

## Purpose
This client-side C++ unit contains local compilation support and compiler capability probing used when a job must run on the submitter instead of a remote daemon. It is also responsible for detecting actual compiler paths and translating “native CPU” flags into explicit architecture arguments.

## Important APIs/Data Structures
Key exported functions are `compiler_path_lookup()`, `find_compiler()`, `compiler_is_clang()`, `compiler_only_rewrite_includes()`, `clang_get_default_target()`, `compiler_get_arch_flags()`, and `build_local()`. The file operates on `CompileJob` objects, builds argument lists as `std::list<std::string>`, and uses `child_pid` plus `user_break_signal` to coordinate signal-safe child termination during local execution.

## Control Flow
Compiler discovery walks `PATH`, skips self-referential masquerade symlinks, and prefers the first real match after any `icecc` symlink chain. `compiler_get_arch_flags()` runs `<compiler> -### -E -` twice, diffs the emitted `cc1` line to isolate the actual arguments implied by `-march/-mcpu/-mtune=native`, and rewrites them for remote use; `build_local()` then assembles the final argv, acquires a local slot lock when needed, optionally routes stderr through a large pipe for post-process colorization, forks, executes the compiler, waits with `wait4()`, restores signal handlers, unlocks the host slot, and returns the shell-style exit status.

## Dependencies
The implementation depends on `client.h`, `comm.h`, `pipes.h`, and service utilities such as `resolve_link()`, `read_command_output()`, `read_command_line()`, `colorify_wanted()`, and `dcc_lock_host()`. It also uses POSIX primitives including `fork`, `execv`, `wait4`, `kill`, `signal`, and `stat`.

## Integration Points
`main.cpp` calls `build_local()` as the direct fallback path when remote compilation is disabled, unavailable, or intentionally bypassed. The architecture-flag extraction functions also support remote scheduling by converting host-specific “native” tuning options into explicit arguments the remote compiler can reproduce.

## Risks
The compiler diffing logic relies on fragile parsing of GCC and Clang diagnostic output around `-###`, so upstream format changes can produce false negatives or malformed flags. The local execution path also mixes lock management, signal handling, and optional stderr capture; if one of those branches regresses, jobs can leak locks or produce duplicated/missing diagnostics.

## Test/Build Signals
The file emits trace logs for invocation strings, path-resolution failures, and local lock problems, which are the main runtime observability hooks. Behavior is also indirectly gated by build-time platform macros such as the Apple-specific Clang handling and by environment variables like `ICECC_CC`, `ICECC_CXX`, `ICECC_REMOTE_CPP`, and `ICECC_CLANG_REMOTE_CPP`.
