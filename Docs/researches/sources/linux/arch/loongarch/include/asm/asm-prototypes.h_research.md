# Research: sources/linux/arch/loongarch/include/asm/asm-prototypes.h

## Purpose
This header declares LoongArch assembly entry points and helper routines so C code can call or reference them with correct prototypes. It centralizes architecture-specific cross-language interfaces.

## Important APIs/Data Structures
Important prototypes include `ret_from_fork`, `ret_from_kernel_thread`, the optional `__ashlti3`/`__ashrti3`/`__lshrti3` `__int128` helpers, and KVM/FPU save-restore entry points such as `kvm_exc_entry`, `kvm_enter_guest`, `kvm_save_fpu`, `kvm_restore_fpu`, `kvm_save_lsx`, `kvm_restore_lsx`, `kvm_save_lasx`, and `kvm_restore_lasx`.

## Control Flow
There is no runtime logic in the header, but the prototypes define control-flow boundaries between C and assembly. They tell the compiler about special entry points that sit on scheduler, thread-start, virtualization, and FPU context-switch paths.

## Dependencies
It depends on generic uaccess and architecture FPU, LBT, MMU-context, page, ftrace, and asm-generic prototype headers. Several declarations are gated by config symbols such as `CONFIG_ARCH_SUPPORTS_INT128`, `CONFIG_CPU_HAS_LSX`, and `CONFIG_CPU_HAS_LASX`.

## Integration Points
The declared `ret_from_*` symbols align with low-level task startup code, while KVM and vector-save helpers integrate with virtualization and context-management code elsewhere in the architecture. The file is also the visible contract that `asmmacro.h`-defined save/restore logic must match.

## Risks
Prototype drift is dangerous because assembly entry points often use unusual calling conventions or attributes like `noinstr` and `__no_stack_protector`. A mismatched declaration can compile cleanly yet mis-handle registers, stack state, or instrumentation.

## Test/Build Signals
Build success across scheduler, KVM, and FPU-related code is the immediate signal. Runtime validation involves task creation, kernel thread startup, and virtualized guest entry/exit paths where these prototypes matter.
