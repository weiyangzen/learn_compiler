# Research: sources/linux/arch/x86/include/asm/compat.h

## Purpose
Provides x86-specific interfaces for 32-bit compatibility ABI support. In this header, the interface is expressed through 1 callable helper(s) plus preprocessor constants that let higher layers inline arch-specific behavior.

## Important APIs/Data Structures
Key callable interfaces: `copy_siginfo_to_user32`. Important types or enums: `compat_stat`, `compat_statfs`, `compat_siginfo`. Notable macros/constants: `_ASM_X86_COMPAT_H`, `compat_mode_t`, `__compat_uid_t`, `compat_dev_t`, `compat_ipc_pid_t`, `compat_statfs`, `COMPAT_UTS_MACHINE`, `__ARCH_NEED_COMPAT_FLOCK64_PACKED`, `COMPAT_USE_64BIT_TIME`, `in_compat_syscall`, `compat_need_64bit_alignment_fixup`, `copy_siginfo_to_user32`.

## Control Flow
Most control flow is inlined into callers. The header encodes small fast paths directly in C or inline assembly, so runtime behavior depends on which helper each caller selects and which build-time configuration blocks are active.

## Dependencies
Direct dependencies are `linux/types.h`, `linux/sched.h`, `linux/sched/task_stack.h`, `asm/processor.h`, `asm/user32.h`, `asm/unistd.h`, `asm-generic/compat.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs 32-bit compatibility ABI support includes this header and then calls or expands the exported names directly.

## Risks
Because consumers often expand this header in assembly or other low-level contexts, even small mistakes can spread widely and become hard to diagnose.

## Test/Build Signals
Relevant signals are compile-time coupling to 7 include(s), 1 declared or inline API surface(s), 12 macro/constant definition(s), header size of about 115 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
