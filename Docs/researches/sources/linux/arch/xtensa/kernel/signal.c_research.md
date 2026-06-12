# Research: sources/linux/arch/xtensa/kernel/signal.c

**Purpose**
Implements Xtensa signal frame construction, signal return, and resume-time signal handling. It preserves Xtensa-specific register windows, optional coprocessor state, alternate stacks, and ABI-specific return trampolines.

**Important APIs/Data Structures**
- `struct rt_sigframe` holding `siginfo`, `ucontext`, Xtensa register extensions, synthesized return code, and saved window slots.
- `setup_sigcontext()` and `restore_sigcontext()` for user-visible machine state marshaling.
- `xtensa_rt_sigreturn()` system call return path.
- `setup_frame()`, `do_signal()`, and `do_notify_resume()` for delivery and restart handling.

**Control Flow**
On delivery, `do_signal()` resolves restart semantics for interrupted syscalls, then `setup_frame()` picks the active signal stack, writes `siginfo`/`ucontext`, serializes register and coprocessor state, and either uses `sa_restorer` or emits an in-frame `rt_sigreturn` trampoline. On return, `xtensa_rt_sigreturn()` validates the frame, restores the blocked mask, reloads registers and Xtensa extension state, restores altstack state, and returns the preserved user register value.

**Dependencies**
- Linux signal core, resume-user-mode helpers, and uaccess routines.
- Xtensa ABI details from `asm/ucontext.h`, `asm/processor.h`, `asm/coprocessor.h`, and syscall numbering.
- Cache maintenance helpers for generated return code.

**Integration Points**
- Completes the trap/exception to userspace resume path via `do_notify_resume()`.
- Shares syscall restart semantics with `kernel/syscall.c` and exception state from trap entry code.
- Coprocessor save/restore integrates with Xtensa lazy coprocessor ownership logic.

**Risks**
- Windowed-register spilling and ABI-dependent frame layout are fragile; corruption here breaks user return in ways that look like random crashes.
- Generated trampoline bytes are endian-sensitive and tied to syscall number width assumptions.
- Bad user pointers or partially restored coprocessor state can turn benign signal delivery into `SIGSEGV`/context corruption.

**Test/Build Signals**
- Build signal: sensitive to `USER_SUPPORT_WINDOWED`, `XTENSA_HAVE_COPROCESSORS`, `CONFIG_BINFMT_ELF_FDPIC`, and `CONFIG_USER_ABI_*`.
- Runtime signal: `pr_debug` logs signal delivery details, and failures commonly surface as forced `SIGSEGV` in `badframe` paths.
