# Research: sources/linux/ipc/Makefile

## Purpose
This Makefile selects which IPC implementation objects are built into the Linux kernel based on configuration symbols. It wires System V IPC, POSIX message queues, IPC namespaces, sysctl support, and compatibility support into the kernel object list.

## Important APIs/Data Structures
The important interface is Kbuild's `obj-$(CONFIG_...) += ...` object selection. It maps `CONFIG_SYSVIPC_COMPAT` to `compat.o`, `CONFIG_SYSVIPC` to `util.o msgutil.o msg.o sem.o shm.o syscall.o`, `CONFIG_SYSVIPC_SYSCTL` to `ipc_sysctl.o`, `CONFIG_POSIX_MQUEUE` to `mqueue.o msgutil.o`, `CONFIG_IPC_NS` to `namespace.o`, and `CONFIG_POSIX_MQUEUE_SYSCTL` to `mq_sysctl.o`.

## Control Flow
There is no runtime control flow in this file. Build-time control flow is declarative: Kbuild evaluates each configuration symbol and appends the corresponding object files to the directory's built-in object list. `msgutil.o` appears in both the SysV IPC and POSIX mqueue selections because it contains shared message allocation/copy helpers and the global `init_ipc_ns` definition needed by either feature family.

## Dependencies
The file depends on Kbuild semantics and the kernel configuration namespace. The object list also reveals source dependencies: SysV IPC requires core IPC utility code plus message, semaphore, shared-memory, and multiplexed syscall implementations; POSIX mqueue requires `mqueue.o` and common message utilities; namespace and sysctl files are independently optional.

## Integration Points
This Makefile is the integration point between `init/Kconfig`-style feature selection and the IPC sources in this directory. It controls whether syscall entry points, namespace lifecycle hooks, `/proc/sys` handlers, `/proc/sysvipc` support compiled through the implementation files, and compat conversion routines are present in a given kernel image.

## Risks
Because several objects share symbols, removing or moving entries can create unresolved references only under specific configuration combinations. The duplicated `msgutil.o` selection is intentional; changing it without understanding combined `CONFIG_SYSVIPC` and `CONFIG_POSIX_MQUEUE` builds can break minimal configurations. Sysctl objects are gated separately from the core IPC implementations, so code must tolerate sysctl support being absent.

## Test/Build Signals
Important build matrix signals include `CONFIG_SYSVIPC=y`, `CONFIG_POSIX_MQUEUE=y`, either feature alone, `CONFIG_IPC_NS=y/n`, compat enabled and disabled, and sysctl enabled and disabled. Successful linkage should include `compat.o` only for SysV IPC compat, `namespace.o` only for IPC namespaces, and the relevant sysctl object only when the matching sysctl configuration is selected.
