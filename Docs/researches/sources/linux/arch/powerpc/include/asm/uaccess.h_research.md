# Research: sources/linux/arch/powerpc/include/asm/uaccess.h

## Purpose
Core user-access implementation for PowerPC, including put/get-user asm sequences, KUAP gating, and bulk copy helpers. The header comment frames it as We use TASK_SIZE_USER64 as TASK_SIZE is not constant Threshold above which VMX copy path is used These are the main single-value transfer routines.  They automatically.

## Important APIs/Data Structures
Key callable entry points include `__typeof__`, `might_fault`, `allow_user_access`, `__put_user_size_goto`, `prevent_user_access`, `BUILD_BUG_ON`, `__get_user_size_goto`, `__get_user_size_allowed`. Important compile-time constants/macros include `_ARCH_POWERPC_UACCESS_H`, `TASK_SIZE_MAX`, `VMX_COPY_THRESHOLD`, `__put_user`, `put_user`, `__put_user_asm_goto`, `__put_user_asm2_goto`, `__put_user_size_goto`. Its direct include surface ties it to `linux/sizes.h`, `asm/processor.h`, `asm/page.h`, `asm/extable.h`, `asm/kup.h`, `asm/asm-compat.h`. The important contract is how the header names address-space limits, page-table or TLB side effects, and memory-attribute transitions that later MM code must obey.

## Control Flow
Control flow is driven by the surrounding MM code: address or page metadata is checked first, then helpers from this header determine whether to touch user mappings, alter page permissions, flush TLB state, or interpret task-size boundaries before returning to the caller.

## Dependencies
Direct include dependencies are `linux/sizes.h`, `asm/processor.h`, `asm/page.h`, `asm/extable.h`, `asm/kup.h`, `asm/asm-compat.h`, `asm-generic/access_ok.h`. Conditional compilation is visibly shaped by `CONFIG_PPC_KERNEL_PREFIXED`, `CONFIG_CC_HAS_ASM_GOTO_OUTPUT`, `CONFIG_ALTIVEC`, `CONFIG_PPC64`, `CONFIG_ARCH_HAS_COPY_MC`, `CONFIG_E500`, `CONFIG_PPC_BARRIER_NOSPEC`. The MM-facing headers depend on page, MMU, and access-control definitions from the wider architecture tree, and they are only meaningful when the matching low-level assembly and MM implementation exist.

## Integration Points
Integration happens through the MM, DMA/IOMMU, fault, and TLB-management code that consumes these limits, flag bits, and helper routines while modifying live mappings or interpreting user-space addresses.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. MM-facing mistakes are especially dangerous because a bad access check, TLB rule, or task-size constant can become a security bug, data corruption, or intermittent crash.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC_KERNEL_PREFIXED`, `CONFIG_CC_HAS_ASM_GOTO_OUTPUT`, `CONFIG_ALTIVEC`, `CONFIG_PPC64`, `CONFIG_ARCH_HAS_COPY_MC`, `CONFIG_E500`. Signals include correct page-attribute transitions, fault-free user copy paths, stable TLB teardown, and expected task address-space boundaries under 32-bit and 64-bit configurations. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `__typeof__`, `might_fault`, `allow_user_access`, `__put_user_size_goto`.
