# Research: sources/llvm-project/libc/src/__support/libc_errno.h

## Purpose
Defines how libc internals refer to errno through `libc_errno`, abstracting system, thread-local, shared, undefined, or external errno storage modes.

## Important APIs/Data Structures
- `LIBC_ERRNO_MODE_*` macros enumerate supported errno strategies.
- In system-inline mode, `libc_errno` is a macro alias to system `errno`.
- In other modes, `Errno` and `extern Errno libc_errno` provide assign/read operators backed by implementation code elsewhere.

## Control Flow
- Default mode resolves to thread-local for full or non-public-packaging builds, and system-inline for public packaging.
- Invalid `LIBC_ERRNO_MODE` values trigger a preprocessor error.
- The non-system branch declares `extern "C" int *__llvm_libc_errno() noexcept;` as the storage accessor hook.

## Dependencies
- System-inline mode includes `<errno.h>`.
- Other modes include errno macro definitions and namespace config.

## Integration Points
- Internal libc implementations include this header instead of using `<errno.h>` directly.
- Unit/hermetic tests are expected to use `libc_errno`; integration tests use regular `errno`.

## Risks
- Shared errno mode explicitly violates normal thread-local errno semantics unless execution is single-threaded.
- Mode selection changes link requirements and symbol availability.

## Test/Build Signals
- Tests should build each supported errno mode and verify assignment/read behavior.
- Packaging builds should confirm whether `libc_errno` is a macro alias or a linked libc object as intended.
