# Research: sources/linux/arch/um/kernel/process.c

## Purpose
- Implements UML task switching, kernel-thread and fork startup paths, idle handling, and the core helpers that drive task context lifetime.

## Important APIs/Data Structures
- Primary callable surface includes `free_stack`, `alloc_stack`, `set_current`, `interrupt_end`, `get_current_pid`, `new_thread_handler`, `fork_handler`, `copy_thread`, `task_pid_nr`, `os_idle_sleep`, `in_atomic`, `need_resched`.
- Exported symbols are `cpu_tasks`, `uml_strdup`.

## Control Flow
- Stack allocation and duplication paths support both forked user tasks and UML kernel threads, with `copy_thread()` selecting either `fork_handler` or `new_thread_handler` and populating the saved `thread_struct` accordingly.
- `__switch_to()` updates the per-CPU `cpu_tasks` pointer, swaps the saved jump buffers, and lets the subarchitecture finish any host-register fixups in `arch_switch_to()`.
- After an interrupt or context change, `interrupt_end()` and the idle helpers drive rescheduling, signal delivery, resume work, or host sleep depending on the current thread flags and time-travel mode.

## Dependencies
- It directly includes `linux/stddef.h`, `linux/err.h`, `linux/hardirq.h`, `linux/mm.h`, `linux/module.h`, `linux/personality.h`, `linux/proc_fs.h`, `linux/ptrace.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Kernel-core dependencies show how this file plugs UML into generic Linux subsystems such as memory management, IRQ handling, boot parameter parsing, or procfs.

## Integration Points
- This is the central task-runtime glue between generic Linux scheduler code, UML's `switch_to` implementation, the SKAS/userspace-entry helpers, and the host sleep/time-travel wrappers.
- It publishes `cpu_tasks`, `get_current_pid()`, and other helpers that many architecture headers and runtime files depend on.
- The exported control flow here is what makes UML threads look like normal Linux tasks even though they run inside a userspace process and bounce through host jump buffers.

## Risks
- The file mixes generic scheduler expectations with architecture-specific jump-buffer switching, so stale `prev_sched` pointers or bad stack setup can fail catastrophically.
- `copy_thread()` has to distinguish kernel-thread and userspace-fork setup correctly, including TLS handling; subtle flag mistakes can produce hard-to-debug child corruption.
- Idle and interrupt-exit paths interact with time-travel mode and signal delivery, making latent ordering bugs show up only under specific scheduling or tracing conditions.

## Test/Build Signals
- Link-time visibility is signaled by exports `cpu_tasks`, `uml_strdup`.
- The file contains no dedicated self-test logic, so validation comes from successful UML builds and the subsystem behavior that exercises these entry points at boot or runtime.
