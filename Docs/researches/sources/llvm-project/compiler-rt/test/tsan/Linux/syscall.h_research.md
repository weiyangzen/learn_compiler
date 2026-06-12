# Research: sources/llvm-project/compiler-rt/test/tsan/Linux/syscall.h

## Purpose
Contains a focused ThreadSanitizer regression test in `syscall.h` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `myfork`, `mypipe`, `myclose`, `myread`, `mywrite`.
- Important runtime APIs exercised: `clone`, `close`, `fork`, `pipe`, `read`, `signal`, `syscall`, `write`.

## Control Flow
Key execution symbols are `myfork`, `mypipe`, `myclose`, `myread`, `mywrite`. Concurrency is introduced through `fork`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- system/library include(s): `fcntl.h`, `sanitizer/linux_syscall_hooks.h`, `signal.h`, `sys/syscall.h`, `sys/types.h`, `unistd.h`
- Linux syscall ABI
- Linux/glibc interceptors

## Integration Points
- Integrates with the local Linux syscall wrapper header shared by syscall tests.

## Risks
- Non-portable Linux/glibc APIs require the feature gates and may fail on unsupported libc or kernel combinations.
- Fork behavior under sanitizer runtime state is sensitive to atfork handling and child-process output ordering.

## Test/Build Signals
- This file has no explicit lit directives in its own body; its signal comes from consumers or the surrounding lit configuration.
