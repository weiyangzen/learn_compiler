# Research: sources/linux/arch/um/include/shared/os.h

## Purpose
- Defines the large shared host-OS abstraction layer that UML code uses for files, sockets, memory mapping, helper processes, futexes, and low-level process control.

## Important APIs/Data Structures
- Key types include declared structs `uml_stat`, `openflags`.
- Primary callable surface includes `of_read`, `of_write`, `of_rdwr`, `of_set_rw`, `of_sync`, `of_create`, `of_trunc`, `of_append`, `os_stat_file`, `os_stat_fd`, `os_access`, `os_set_exec_close`.
- Important constants/macros include `CATCH_EINTR`, `OS_TYPE_FILE`, `OS_TYPE_DIR`, `OS_TYPE_SYMLINK`, `OS_TYPE_CHARDEV`, `OS_TYPE_BLOCKDEV`, `OS_TYPE_FIFO`, `OS_TYPE_SOCK`, `OS_ACC_F_OK`, `OS_ACC_X_OK`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `of_read`, `of_write`, `of_rdwr`, `of_set_rw`, `of_sync`, `of_create`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `irq_user.h`, `longjmp.h`, `mm_id.h`, `linux/types.h`, `sys/types.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `irq_user.h`, `longjmp.h`, `mm_id.h`, `linux/types.h`, `sys/types.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Because this is a shared UML header, dependency choices matter on both sides of the split architecture: host-side support code and kernel-side UML code must both be able to consume the contract.

## Integration Points
- The file is part of the ABI boundary between UML kernel code and the host-side support process, so both compile domains integrate through the same definitions.

## Risks
- Host resource management is a primary risk area here: short I/O, failed ioctls, or incomplete cleanup can leak descriptors or leave guest-visible state inconsistent.
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.
- ABI and input-parsing behavior are worth watching because malformed command-line text or user buffers can steer early boot or low-level access paths.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
