# Research: sources/linux/arch/parisc/kernel/signal.c

## Purpose
Implements native PARISC signal delivery and return, including rt-sigframe construction, syscall-restart handling, and vDSO trampoline selection.

## Important APIs/Data Structures
- Functions: `restore_sigcontext()`, `sys_rt_sigreturn()`, `get_sigframe()`, `setup_sigcontext()`, `handle_signal()`, `check_syscallno_in_delay_branch()`, `syscall_restart()`, `insert_restart_trampoline()`, `do_signal()`, `do_notify_resume()`, `test_thread_flag()`.
- Key data structures: `struct rt_sigframe`, `struct compat_rt_sigframe`, `struct ksignal`.
- Notable macros/constants: `DEBUG_SIG`, `DEBUG_SIG_LEVEL`, `DBG`, `A`.

## Control Flow
Signal delivery builds a native or compat rt-sigframe, stores `siginfo` and `ucontext`, selects a vDSO trampoline, and rewrites the return state to enter the handler. Sigreturn reverses that process by restoring masks, altstack state, and registers from user memory. Interrupted syscalls are either rewound in place or redirected through a restart trampoline depending on the error code and handler state.

## Dependencies
- Direct header dependencies include `<linux/sched.h>`, `<linux/sched/debug.h>`, `<linux/mm.h>`, `<linux/smp.h>`, `<linux/kernel.h>`, `<linux/signal.h>`, `<linux/errno.h>`, `<linux/wait.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Delayed-branch syscall restart logic is architecture-specific and depends on decoding user instructions correctly.
- Frame layout and trampoline offsets are debugger- and libc-visible ABI, so even small drift can break userspace recovery.
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `DEBUG_SIG`, `DEBUG_SIG_LEVEL`, `DBG`, `A`, so table or mask drift can be high impact.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
