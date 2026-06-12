# Research: sources/linux/arch/x86/kernel/process_64.c

## Purpose
This file contains the 64-bit-specific process backend: rich register dumping, FS/GS base save/restore logic, 64-bit `__switch_to()`, compatibility startup helpers, personality changes, and 64-bit `arch_prctl` handling including LAM and shadow stack controls.

## Important APIs/Data Structures
Important APIs are `__show_regs()`, `current_save_fsgs()`, `x86_fsbase_read_task()`, `x86_gsbase_read_task()`, `x86_fsbase_write_task()`, `x86_gsbase_write_task()`, `start_thread()`, `compat_start_thread()`, `__switch_to()`, `set_personality_64bit()`, `set_personality_ia32()`, and `do_arch_prctl_64()`. The file manipulates `thread_struct` selector/base fields and `mm->context` flags for vdso, uprobe-ia32, and LAM.

## Control Flow
The hot path is `__switch_to()`: save FPU state, save FSGS state, load TLS, restore ES/DS and FS/GS selectors/bases, switch PKRU, update current-task pointers and `sp0`, run `switch_to_extra()`, apply the AMD SYSRET SS workaround, and program resctrl/AMD workload history state. `do_arch_prctl_64()` handles set/get FS/GS base, VDSO remapping, address-tagging enablement, and shadow-stack operations, with separate logic for current vs remote tasks.

## Dependencies
It depends on FSGSBASE support, FRED/Xen GS semantics, PKRU, LDT access, vdso mapping, address masking/LAM, shadow stack code, compat execution support, and resctrl.

## Integration Points
`process.c` calls `current_save_fsgs()` during fork setup. Ptrace and other register-access code use the FS/GS base helpers. Exec personality selection and `arch_prctl` syscalls land here, making this file part of the user ABI surface.

## Risks
Selector/base semantics are easy to get wrong, especially when FSGSBASE is absent or when current-task state differs from cached thread fields. Several helpers require interrupts disabled because GS points at per-CPU data. LAM enablement also has mm-threading constraints enforced here.

## Test/Build Signals
Successful `arch_prctl`, correct compat exec behavior, stable context switches across FSGSBASE and non-FSGSBASE hardware, and correct ptrace-visible FS/GS state are the key signals.
