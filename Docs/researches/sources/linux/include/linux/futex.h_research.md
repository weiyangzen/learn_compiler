# Research: sources/linux/include/linux/futex.h

## Purpose
This header declares the kernel futex interface and the key representation used to hash private and shared futex wait queues. It also provides task lifecycle hooks for robust futex and priority-inheritance state.

## Important APIs/Data Structures
`union futex_key` is the central structure, with shared inode-sequence keys, private mm/address keys, and common hash words. `FUT_OFF_INODE` and `FUT_OFF_MMSHARED` encode key type in low offset bits. `FUTEX_STATE_OK`, `FUTEX_STATE_EXITING`, and `FUTEX_STATE_DEAD` describe task exit state. APIs include `futex_init_task()`, `futex_exit_recursive()`, `futex_exit_release()`, `futex_exec_release()`, `do_futex()`, and optional private-hash helpers.

## Control Flow
Tasks initialize futex fields during task setup. Futex syscalls funnel into `do_futex()`, which uses user addresses and mapping properties to create comparable keys. Exit and exec hooks release robust-list and PI state. Optional per-mm hash setup is wired through mm initialization and teardown.

## Dependencies
The header depends on scheduler task state, `ktime_t`, mm types, user pointers, mutex/list fields embedded in `task_struct`, and UAPI futex operation constants.

## Integration Points
It connects syscall handling, task lifecycle, robust futex cleanup, mm lifecycle, and optional private futex hash allocation. Threading libraries interact indirectly through the futex syscall ABI.

## Risks
`union futex_key` layout is hash-sensitive; rearranging fields can break hashing. Disabled `CONFIG_FUTEX` stubs return `-EINVAL`, so syscall and architecture code must cope. Exit-state transitions and robust-list cleanup are concurrency-sensitive.

## Test/Build Signals
Build with `CONFIG_FUTEX`, `CONFIG_COMPAT`, and `CONFIG_FUTEX_PRIVATE_HASH` variations. Runtime signals include futex syscall tests, robust-list exit tests, PI futex tests, exec cleanup, and hash allocation teardown.
