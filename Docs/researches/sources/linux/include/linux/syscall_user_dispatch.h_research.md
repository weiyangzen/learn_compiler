# Research: sources/linux/include/linux/syscall_user_dispatch.h

## Purpose
This header declares syscall user dispatch control helpers. The feature lets selected syscalls be redirected or trapped based on task configuration and a userspace selector.

## Important APIs/Data Structures
APIs include `set_syscall_user_dispatch()`, `clear_syscall_work_syscall_user_dispatch()`, `syscall_user_dispatch_get_config()`, and `syscall_user_dispatch_set_config()`. With `CONFIG_GENERIC_ENTRY`, these are real declarations or a macro clearing `SYSCALL_USER_DISPATCH` task work; otherwise they are inline stubs returning `-EINVAL` or doing nothing.

## Control Flow
Configuration sets mode, address range offset/length, and selector pointer. Entry code can consult the task's syscall user dispatch state and selector to decide whether a syscall proceeds normally or enters dispatch handling. Config get/set helpers move configuration through a userspace ABI buffer.

## Dependencies
The header depends on `linux/thread_info.h` and `linux/syscall_user_dispatch_types.h`. Real operation requires generic entry support.

## Integration Points
It integrates with generic syscall entry work flags, task state, and userspace ABI configuration paths. It is paired with the state layout in `syscall_user_dispatch_types.h`.

## Risks
Selector pointers are userspace addresses and must be validated/used carefully in implementation code. Disabled generic entry returns `-EINVAL`, so callers must report unsupported configuration. Incorrect clearing of syscall work flags can leave stale dispatch behavior.

## Test/Build Signals
Build signals include `CONFIG_GENERIC_ENTRY` enabled and disabled compilation. Runtime signals include successful set/get config, correct syscall dispatch decisions inside and outside configured ranges, and expected `-EINVAL` on unsupported builds.
