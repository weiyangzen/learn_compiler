# Research: sources/icecream/client/util.h

## Purpose
This header exposes the shared client utility surface used by the Icecream client’s local and remote execution paths. It centralizes prototypes for lock management, output policy, signal helpers, path resolution, and working-directory lookup.

## Important APIs/Data Structures
The header declares descriptor helpers (`set_cloexec_flag`, `dcc_ignore_sigpipe`), output helpers (`colorify_output`, `colorify_wanted`, `compiler_has_color_output`, `output_needs_workaround`), filesystem helpers (`resolve_link`, `get_cwd`), lock helpers (`dcc_lock_host`, `dcc_unlock`, `dcc_locked_fd`), and the small RAII class `HostUnlock` whose destructor releases the current host lock.

## Control Flow
The file itself contains no runtime logic. Its only behavioral element is the `HostUnlock` destructor, which guarantees `dcc_unlock()` is called when a scoped instance leaves scope.

## Dependencies
It depends on `<string>` and `services/util.h`, and forward-declares `CompileJob` to keep the header lightweight. Consumers must link against the implementation in `util.cpp`.

## Integration Points
This header is imported by high-level client units such as `main.cpp`, `local.cpp`, and `remote.cpp`. The `HostUnlock` helper is especially important in `remote.cpp`, where it ensures locks are dropped even when exceptions occur during preprocessing or network transfer.

## Risks
Because the header exposes policy-rich helpers without documenting semantics inline, consumers need to know the implementation details to avoid misusing them, especially around lock lifetime and colorization behavior. The declared `dcc_locked_fd()` is also a potential maintenance hazard if callers expect it and the implementation surface diverges elsewhere.

## Test/Build Signals
There are no direct test hooks here. The most important signal is structural: the presence of `HostUnlock` indicates that parts of the client rely on exception-safe or early-return-safe unlock behavior rather than strictly paired manual calls.
