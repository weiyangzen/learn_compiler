# Research: sources/linux/arch/x86/kvm/cpuid.h

## Purpose

This header defines the public internal interface for KVM x86 CPUID handling. It exposes the global capability table, vCPU CPUID lookup helpers, ioctl entry points, xstate sizing helpers, GPA legality helpers, and small predicates that let the rest of KVM reason about guest CPU capabilities without re-parsing raw CPUID entries everywhere.

## Important APIs/data structures

- `extern u32 kvm_cpu_caps[NR_KVM_CPU_CAPS]` and `extern bool kvm_is_configuring_cpu_caps`: global state shared with `cpuid.c`.
- `kvm_finalize_cpu_caps()`: closes the capability-initialization window and asserts the state machine is being used correctly.
- `kvm_vcpu_after_set_cpuid()`: hook exposed so other code can trigger the same derived-state refresh after CPUID changes.
- `kvm_find_cpuid_entry2()`, `kvm_find_cpuid_entry_index()`, and `kvm_find_cpuid_entry()`: the canonical lookup interface for userspace-supplied `struct kvm_cpuid_entry2` arrays.
- `KVM_CPUID_INDEX_NOT_SIGNIFICANT`: sentinel used to distinguish "architecturally unindexed lookup" from an actual subleaf value.
- Ioctl declarations: `kvm_dev_ioctl_get_cpuid()`, `kvm_vcpu_ioctl_set_cpuid()`, `kvm_vcpu_ioctl_set_cpuid2()`, and `kvm_vcpu_ioctl_get_cpuid2()`.
- Runtime query helpers: `kvm_cpuid()`, `cpuid_query_maxphyaddr()`, `cpuid_query_maxguestphyaddr()`, and `kvm_vcpu_reserved_gpa_bits_raw()`.
- Inline capability mutators and predicates such as `cpuid_entry_override()`, `guest_cpuid_has()`, `guest_cpu_cap_set()/clear()/change()`, `kvm_cpu_cap_set()/clear()/has()`, `guest_pv_has()`, `supports_cpuid_fault()`, and vendor/family/model helpers.

## Control flow

- Callers typically interact with the header through the inline lookup helpers. They hide the detail that CPUID entries are stored as a flat array on `vcpu->arch` and that some leaves ignore `ECX` as an index.
- The global capability lifecycle is guarded through `kvm_initialize_cpu_caps()` in the `.c` file and `kvm_finalize_cpu_caps()` here. The mutator inlines all assert that capability edits only happen while configuration is active.
- Feature propagation normally follows a two-step pattern: `cpuid.c` computes the authoritative global KVM support bitmaps, then other KVM subsystems use helpers like `guest_cpu_cap_has()` or `guest_cpuid_has()` to make per-vCPU decisions.
- GPA and address validation helpers fold CPUID-derived state into common predicates (`kvm_vcpu_is_legal_gpa()`, `page_address_valid()`), so downstream code does not have to duplicate physical-address-mask logic.

## Dependencies

- The header depends on `reverse_cpuid.h` for the reverse feature-to-leaf mapping used by capability propagation.
- It also pulls in `<asm/cpu.h>`, `<asm/processor.h>`, and `<uapi/asm/kvm_para.h>` for feature encodings, CPU helpers, and paravirtual ABI constants.
- Almost every inline assumes access to `struct kvm_vcpu` and its `arch` substructure from the wider KVM x86 core.

## Integration points

- `cpuid.c` is the implementation partner for all non-inline declarations in this header.
- MMU code uses the GPA helpers to reject illegal guest physical addresses based on CPUID-derived MAXPHYADDR.
- Emulator, MSR, PMU, vendor backends, and paravirtual code can ask simple questions like "is the guest AMD-compatible?", "does the guest expose XSAVES?", or "is CPUID faulting supported?" without open-coding CPUID table traversal.
- Because `guest_pv_has()` falls back to permissive behavior when enforcement is disabled, paravirtual feature consumers integrate here as a policy boundary between userspace-enforced and KVM-default behavior.

## Risks

- This header embeds policy in inlines, not just declarations. Misusing `guest_cpuid_has()` versus `guest_cpu_cap_has()` can change semantics, especially for `XSAVES`, which is explicitly called out as a special case.
- The `KVM_CPUID_INDEX_NOT_SIGNIFICANT` sentinel must be treated as a `u64`; the comment warns that narrower handling can create false positives when comparing indexed leaves.
- Capability mutators assert that initialization is in progress. Calling them outside the intended window is a correctness bug, not just a style issue.
- The helpers expose both raw CPUID-table queries and derived capability queries. Mixing them carelessly can create disagreements between userspace's CPUID model and KVM's effective runtime view.

## Test/build signals

- The file is heavily inline-driven and relies on `BUILD_BUG_ON(...)`, `WARN_ON_ONCE(...)`, and strong type assumptions, which indicates compile-time structure/layout validation is part of the design.
- The declaration surface maps directly onto userspace ioctls and core KVM vCPU flows, so build breakage here would ripple broadly through KVM x86 code.
- There are no direct tests in the header; the main quality signals are its assertion-bearing inlines and the fact that it centralizes feature/gpa queries other subsystems are expected to reuse instead of duplicating logic.
