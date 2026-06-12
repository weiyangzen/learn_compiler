# Research: sources/linux/arch/x86/kernel/paravirt-spinlocks.c

## Purpose
This file isolates the x86 paravirtual spinlock hook defaults so they can be built in a tracing-compatible way and swapped out cleanly by hypervisor-specific code.

## Important APIs/Data Structures
Key items are the static key `virt_spin_lock_key`, the exported `pv_ops_lock` table, `native_pv_lock_init()`, `paravirt_set_cap()`, and the native thunked helpers `__native_queued_spin_unlock()` and `__native_vcpu_is_preempted()`.

## Control Flow
On SMP builds, `native_pv_lock_init()` checks `X86_FEATURE_HYPERVISOR` and enables the static branch that lets qspinlock take the paravirt-aware path. If `CONFIG_PARAVIRT_SPINLOCKS` is enabled, `pv_ops_lock` starts with native implementations and `paravirt_set_cap()` advertises PV unlock/preempt features only if some later setup replaced the native hooks.

## Dependencies
It depends on qspinlock internals, paravirt thunk macros, jump labels, and CPU feature detection.

## Integration Points
`pv_ops_lock` is consumed by generic queued spinlock code and by hypervisor backends that patch the function pointers. The feature bits set here affect later mitigation and scheduling decisions that key off advertised PV capabilities.

## Risks
The logic is simple but configuration-sensitive. If a backend fails to replace the native hooks before capability advertisement, the guest may miss useful optimizations; if it replaces them incorrectly, the kernel can expose PV capabilities it cannot actually honor.

## Test/Build Signals
Presence depends on `CONFIG_SMP` and `CONFIG_PARAVIRT_SPINLOCKS`. Runtime confirmation is indirect: the static key and CPU capability bits determine whether paravirt spinlock fast paths activate.
