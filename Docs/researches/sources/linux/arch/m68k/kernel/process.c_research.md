# Research: sources/linux/arch/m68k/kernel/process.c

## Purpose
This file implements m68k-specific process lifecycle behavior: idle, reboot/halt/poweroff hooks, register dumping, clone wrappers, thread-frame construction, FPU state copying, and wait-channel discovery.

## Important APIs/data structures
Key functions are `arch_cpu_idle()`, `machine_restart()`, `machine_halt()`, `machine_power_off()`, `show_regs()`, `flush_thread()`, `m68k_clone()`, `m68k_clone3()`, `copy_thread()`, `elf_core_copy_task_fpregs()`, and `__get_wchan()`. It manipulates `struct task_struct`, `struct kernel_clone_args`, `struct switch_stack`, and `struct pt_regs`.

## Control flow
Clone wrappers extract arguments from saved registers because m68k syscall ABI passes them on the stack/register frame differently from generic expectations. `copy_thread()` builds either a kernel-thread frame or a copied user frame, sets return trampolines (`ret_from_fork` or `ret_from_kernel_thread`), records USP/TLS, and snapshots FPU state when present. Power-management and restart paths simply delegate to machine hooks then spin forever.

## Dependencies
It depends on scheduler/task-stack internals, trap/setup headers, machine callbacks from `asm/machdep.h`, and optional FPU support.

## Integration points
`process.h` publishes the clone wrappers. Trap and signal code consume the same `pt_regs`/thread-state layout. Core dumping and ptrace rely on the register/FPU conventions established here.

## Risks
This file encodes ABI details directly in register extraction and frame layout. Any mismatch with entry assembly or `switch_stack` structure definitions would break fork/clone semantics or kernel-thread startup.

## Test/build signals
Successful fork/clone, TLS setup, backtraces via `__get_wchan()`, and correct FPU state across exec/core-dump paths are the main runtime signals. Build-time coverage depends heavily on `CONFIG_FPU`.
