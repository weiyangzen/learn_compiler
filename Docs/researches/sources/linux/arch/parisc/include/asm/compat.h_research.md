# Research: sources/linux/arch/parisc/include/asm/compat.h

## Purpose
Architecture header that defines PARISC 32-bit compatibility ABI structures and syscall translation helpers.

## Important APIs/Data Structures
Named structures: `struct compat_stat`, `struct compat_sigcontext`, `struct compat_ipc64_perm`, `struct compat_semid64_ds`, `struct compat_msqid64_ds`, `struct compat_shmid64_ds`. Typedefs/aliases: `compat_mode_t`, `compat_ipc_pid_t`, `compat_nlink_t`. Defined inline/local routines: `__is_compat_task`, `is_compat_task`. Important macros/constants: `compat_mode_t`, `compat_ipc_pid_t`, `compat_ipc64_perm`, `COMPAT_UTS_MACHINE`, `COMPAT_ELF_NGREG`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_COMPAT`.

## Dependencies
Direct include dependencies: `linux/types.h`, `linux/sched.h`, `linux/thread_info.h`, `asm-generic/compat.h`. Behavior/layout depends on config guards such as `CONFIG_COMPAT`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_COMPAT` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
