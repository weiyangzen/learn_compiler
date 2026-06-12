# Research: sources/linux/arch/x86/include/uapi/asm/sigcontext.h

## Purpose
Defines the x86 signal-frame machine context ABI, including classic FPU state, FXSR/XSTATE extensions, and the 32-bit and 64-bit `sigcontext` register layouts.

## Important APIs/Data Structures
Important data structures are `_fpreg`, `_fpxreg`, `_xmmreg`, `_fpstate_32`, `_fpstate_64`, `_header`, `_ymmh_state`, `_xstate`, `sigcontext_32`, `sigcontext_64`, and the exported `sigcontext` form selected per ABI. The xstate magic values `FP_XSTATE_MAGIC1` and `FP_XSTATE_MAGIC2` are also central.

## Control Flow
During signal delivery the kernel serializes register and FPU/xstate information into these layouts on the user stack. Signal trampolines and unwinding/debugging code then read them back, and `sigreturn` paths rely on the same format to restore execution state.

## Dependencies
Includes `linux/compiler.h` and `linux/types.h`. It is conceptually connected to `ucontext.h`, `signal.h`, ptrace structures, and the x86 FPU/xstate management code.

## Integration Points
A critical ABI seam between kernel signal handling and userspace runtimes, debuggers, crash handlers, and language runtimes that inspect machine context.

## Risks
Very high ABI sensitivity. Field ordering, packing, and xstate extension markers must remain exact or signal delivery/restoration will corrupt execution state. The FPU/xstate area is especially fragile across feature expansion.

## Test/Build Signals
Build signal is inclusion by libc and low-level runtime code. Runtime signal is correct signal delivery, unwinding, crash handling, and `sigreturn` across CPUs with varied xstate features.
