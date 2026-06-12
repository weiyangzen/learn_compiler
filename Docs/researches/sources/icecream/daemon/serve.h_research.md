# Research: sources/icecream/daemon/serve.h

## Purpose
This header exposes the daemon’s local compile entrypoint implemented in `serve.cpp` and the shared niceness knob used when spawning compile workers.

## Important APIs/Data Structures
- `extern int nice_level`: global niceness value applied to compile and environment helper children.
- `int handle_connection(const std::string&, CompileJob*, MsgChannel*, int&, unsigned int, uid_t, gid_t);`
  - `basedir`: environment cache root.
  - `job`: compile request being executed.
  - `serv`: client message channel.
  - `out_fd`: returned pipe descriptor carrying job statistics from child to parent.
  - `mem_limit`: per-job memory limit in megabytes.
  - `user_uid`/`user_gid`: identity used inside the environment.

## Control Flow
1. Callers include the header to obtain the declaration of `handle_connection()`.
2. The daemon passes a pending compile request into `handle_connection()`.
3. `serve.cpp` forks a child, returns the child PID to the caller, and later the caller watches `out_fd` for completion statistics.

## Dependencies
- Forward declarations for `CompileJob` and `MsgChannel`.
- Uses `uid_t` and `gid_t`, so compilation depends on system type definitions being available through transitive includes.

## Integration Points
- Included by `daemon/main.cpp`, which is the only direct caller in the listed subset.
- Serves as the narrow public seam between the daemon event loop and the compile-worker implementation.

## Risks
- The header is intentionally thin; most behavioral expectations are implicit. Callers must already know ownership rules for `job`, `serv`, and `out_fd`.
- Because `nice_level` is a writable global, unrelated code can affect worker scheduling priority without type-level scoping.

## Test/Build Signals
- Build signal is straightforward: if the daemon can compile and link against `serve.cpp`, this interface remains consistent.
- Runtime validation happens indirectly through successful job dispatch from `main.cpp` into `handle_connection()`.
