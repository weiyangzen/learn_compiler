# Research: sources/linux/arch/powerpc/lib/vmx-helper.c

## Purpose
Provides tiny entry/exit helpers for PowerPC VMX/Altivec-assisted copy and memory operations. The functions bracket critical sections so callers can use vector instructions without losing context ownership or scheduling at unsafe times.

## Important APIs/Data Structures
Important APIs are `enter_vmx_usercopy()`, `exit_vmx_usercopy()`, `enter_vmx_ops()`, and `exit_vmx_ops()`. They manipulate preemption state, pagefault masking, and the kernel Altivec enable/disable helpers.

## Control Flow
`enter_vmx_usercopy()` refuses to run in interrupt context, disables preemption and page faults, and enables kernel Altivec. `exit_vmx_usercopy()` tears that down and uses the decrementer hack to trigger rescheduling later instead of calling the scheduler directly while KUAP is open. The `*_ops` variants are simpler wrappers used in contexts such as kexec with MMU-off constraints.

## Dependencies
Depends on `linux/uaccess.h`, hardirq helpers, and `asm/switch_to.h` for Altivec context management.

## Integration Points
These helpers sit underneath optimized usercopy and memcpy-style VMX paths. Their return conventions are chosen to match tail-call optimized copy helpers.

## Risks
The biggest risk is misuse outside the documented calling contexts, especially around scheduling, page faults, and MMU-off execution. `enter_vmx_ops()` returning early in interrupt context is deliberate, so callers must handle the scalar fallback path correctly.

## Test/Build Signals
Build signals are the exported symbols for reuse by assembly and C fast paths. No file-local self-test exists in the provided subset.
