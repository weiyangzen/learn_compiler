# Research: sources/linux/arch/x86/include/asm/kvm_para.h

## Purpose
Provides x86 KVM guest-side paravirtualization helpers: hypercall wrappers, paravirtual clock declarations, async page fault support, and feature/hint discovery.

## Important APIs/Data Structures
- `KVM_HYPERCALL` chooses `vmcall` or `vmmcall` through the alternatives framework.
- `kvm_hypercall0()` through `kvm_hypercall4()` and `kvm_sev_hypercall3()` define the calling convention for KVM guest hypercalls.
- `kvm_para_available()`, `kvm_arch_para_features()`, `kvm_arch_para_hints()`, `kvm_read_and_reset_apf_flags()`, and `kvm_handle_async_pf()` expose guest capability and async PF state.
- `kvmclock_init()`, `kvmclock_disable()`, and `kvm_spinlock_init()` are declared for the guest clock and paravirtual spinlock paths.

## Control Flow
- The hypercall wrappers first check `X86_FEATURE_TDX_GUEST`; TDX guests bypass the normal `vmcall`/`vmmcall` path and use `tdx_kvm_hypercall()`.
- For normal KVM guests, arguments are placed in `rax`, `rbx`, `rcx`, `rdx`, and `rsi` according to the documented ABI and issued via inline assembly.
- Async PF handling is guarded by the `kvm_async_pf_enabled` static key, which keeps the common fast path cheap when the feature is disabled.

## Dependencies
- Depends on processor and alternatives support, interrupt definitions, the UAPI KVM paravirtual ABI, and TDX guest helpers.
- The API surface is split sharply by `CONFIG_KVM_GUEST` and `CONFIG_PARAVIRT_SPINLOCKS`.

## Integration Points
- Used by guest-side KVM clock, scheduler, async PF, and paravirtual spinlock code.
- Acts as the glue between generic guest code and the x86 calling conventions expected by the KVM hypervisor and confidential-VM backends.

## Risks
- The hypercall ABI is register-sensitive; incorrect argument placement or assuming more than four payload registers will break guest/hypervisor communication.
- Callers must tolerate extensive stub behavior when KVM guest support is not built in, because the header returns zeros or false values in that configuration.

## Test/Build Signals
- The main build signals are `CONFIG_KVM_GUEST`, `CONFIG_PARAVIRT_SPINLOCKS`, and `X86_FEATURE_TDX_GUEST`.
- The use of `DECLARE_STATIC_KEY_FALSE(kvm_async_pf_enabled)` indicates the async PF path is expected to be performance-sensitive and selectively enabled at runtime.
