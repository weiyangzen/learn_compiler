# Research: sources/linux/arch/x86/kvm/hyperv.h

## Purpose
This header defines the public KVM x86 Hyper-V interface used by the rest of the KVM x86 code. It provides feature constants, state-casting helpers, Hyper-V helper inlines, and the callable API for Hyper-V MSRs, hypercalls, SynIC, timers, CPUID, and lifecycle hooks.

## Important APIs/data structures
- Inline converters `to_kvm_hv()`, `to_hv_vcpu()`, `to_hv_synic()`, `hv_synic_to_vcpu()`, `to_hv_syndbg()`, `to_hv_stimer()`, and `hv_stimer_to_vcpu()` define the standard path from generic KVM objects to Hyper-V state.
- Public entry points include `kvm_hv_set_msr_common()`, `kvm_hv_get_msr_common()`, `kvm_hv_hypercall()`, `kvm_hv_irq_routing_update()`, `kvm_hv_synic_set_irq()`, `kvm_hv_activate_synic()`, `kvm_hv_process_stimers()`, `kvm_hv_setup_tsc_page()`, `kvm_hv_set_cpuid()`, and `kvm_get_hv_cpuid()`.
- Inline policy helpers such as `kvm_hv_hypercall_enabled()`, `kvm_hv_synic_has_vector()`, `kvm_hv_synic_auto_eoi_set()`, `kvm_hv_has_stimer_pending()`, and `kvm_hv_invtsc_suppressed()` expose fast-path feature state.
- The header also defines SynDbg CPUID/MSR constants that are intentionally outside the documented TLFS but required for KDNet guests.

## Control flow
- The runtime flow implied by the header is: allocate Hyper-V state, set Hyper-V CPUID cache, accept MSR/hypercall traffic, process pending synthetic timers, and tear down Hyper-V state on vCPU/VM destruction.
- Fast-path callers use inlines to avoid repeated null checks and container arithmetic when LAPIC, EOI, IRQ, or nested paths need Hyper-V state.
- The `#else` section supplies stubbed behavior when `CONFIG_KVM_HYPERV` is disabled so callers can compile without sprinkling their own config guards.

## Dependencies
- Depends on `linux/kvm_host.h` for KVM core structures and on `x86.h` for x86-specific helpers like guest-mode detection and request semantics.
- Expects Hyper-V-specific fields inside `struct kvm_arch` and `struct kvm_vcpu_arch` to already exist in the broader KVM type definitions.

## Integration points
- `irq.c`, LAPIC/EOI logic, nested virtualization, and timekeeping code include this header to discover Hyper-V capabilities and call into `hyperv.c`.
- Userspace-facing KVM ioctls for Hyper-V eventfds and CPUID enumeration are declared here so x86 KVM ioctl code can forward to the implementation.
- The stubs in the disabled-config branch preserve the same call sites while degrading to no-op or error-return behavior.

## Risks
- Many helpers assume `vcpu->arch.hyperv` was allocated if Hyper-V is enabled; misuse of the inlines without initialization discipline would lead to null dereferences.
- The `kvm_hv_invtsc_suppressed()` decision influences guest CPUID visibility, so incorrect CPUID cache setup in callers can expose inconsistent invariant-TSC behavior.
- The header uses several fast-path inlines that trade explicit control flow for speed, which makes state invariants more important.

## Test/build signals
- The entire functional interface is under `#ifdef CONFIG_KVM_HYPERV`, with exhaustive stub coverage in the `#else` branch.
- The exposed API surface is broad, which signals that this header is a stable internal contract rather than a local helper file.
- Inline helpers encode behavior assumptions used in performance-sensitive paths, which means compile coverage across both config branches is important.
