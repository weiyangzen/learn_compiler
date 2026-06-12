# Research: sources/linux/arch/microblaze/kernel/signal.c

## Purpose
Implements MicroBlaze signal delivery, signal-frame construction, and `rt_sigreturn`.

## Important APIs/Data Structures
Defines `struct sigframe`, `struct rt_sigframe`, `restore_sigcontext()`, `sys_rt_sigreturn()`, `setup_sigcontext()`, `get_sigframe()`, `setup_rt_frame()`, `handle_restart()`, `handle_signal()`, `do_signal()`, and `do_notify_resume()`.

## Control Flow
`sys_rt_sigreturn()` validates the user frame at the current SP, restores the blocked signal mask, general registers, and altstack, then returns the restored `r3` value. Signal delivery uses `get_sigframe()` to choose the correct stack, writes siginfo/ucontext state, synthesizes a two-instruction user trampoline that invokes `__NR_rt_sigreturn`, flushes caches over that trampoline, then repoints registers so execution jumps to the user handler with signum/siginfo/ucontext arguments. `handle_restart()` converts restartable syscall return codes either into `-EINTR` or into a PC rewind. `do_notify_resume()` runs pending signal delivery and generic resume work.

## Dependencies
Depends on `struct pt_regs`, ucontext/sigcontext layouts, user-access helpers, cache flush helpers, and generic signal machinery.

## Integration Points
Entered from the return-to-user assembly path in `entry.S`. Interacts with page tables while locating and flushing the in-user trampoline bytes.

## Risks
The code writes executable bytes into user memory and must flush D-cache/I-cache correctly. Restart handling depends on the trap instruction being exactly four bytes so the PC rewind re-executes the syscall trap.

## Test/Build Signals
Runtime signals are correct delivery of signals, proper restart vs `EINTR` behavior, and successful return through `rt_sigreturn`.
