# Research: sources/linux/arch/mips/kernel/ptrace32.c

## Purpose
This file implements compat ptrace handling for 32-bit debuggers operating in mixed-width MIPS environments, especially 32-bit tracer versus 64-bit tracee cases and 32-bit ptrace request encodings.

## Important APIs/data structures
- `compat_arch_ptrace(struct task_struct *child, compat_long_t request, compat_ulong_t caddr, compat_ulong_t cdata)`: the central compat ptrace dispatcher.
- It reuses native helpers such as `ptrace_getregs`, `ptrace_setregs`, `ptrace_getfpregs`, `ptrace_setfpregs`, `ptrace_get_watch_regs`, and `ptrace_set_watch_regs`.
- It directly inspects `task_pt_regs(child)` and FPU/DSP thread state for compat `PTRACE_PEEKUSR` and `PTRACE_POKEUSR`.

## Control flow
The dispatcher switches on compat ptrace requests. Compat peek/poke text/data paths first fetch a 32-bit user pointer that names the remote 64-bit address, then perform `ptrace_access_vm()` with 4-byte transfers. Compat USER-area accesses translate register-number requests into trap-frame, FPU, or DSP state reads/writes, including syscall-number refresh when argument or syscall registers change. Requests that match native register-set helpers are forwarded directly, and anything else falls back to `compat_ptrace_request()`.

## Dependencies
The file depends on compat kernel types, native ptrace helpers from `ptrace.c`, `ptrace_access_vm()`, MIPS FPU/DSP helpers, and task/thread register layouts. It also relies on ABI flag checks such as `TIF_32BIT_FPREGS` to interpret register packing correctly.

## Integration points
It provides the architecture hook used by the generic compat ptrace layer. In practice it complements `ptrace.c` by adapting request formats and width assumptions rather than duplicating the whole ptrace implementation.

## Risks
Mixed-width ptrace is easy to get wrong because user pointers, register widths, and sign extension all differ. This file explicitly notes that 32-bit/64-bit strace mixtures are not fully solved. Mistakes here can silently read or write the wrong remote address or corrupt FPU register interpretation for compat tasks.

## Test/build signals
The build signal is successful compilation on kernels that enable compat support. Runtime validation requires compat ptrace tests that exercise peek/poke, USER-area register access, thread-area fetches, and watch/FPU register access from 32-bit tracers against both compat and native-width tracees.
