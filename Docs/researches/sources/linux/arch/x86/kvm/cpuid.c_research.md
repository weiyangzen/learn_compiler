# Research: sources/linux/arch/x86/kvm/cpuid.c

## Purpose

This file is KVM's x86 CPUID policy engine. It initializes the global set of CPU features KVM is willing to virtualize, builds supported/emulated CPUID leaves for userspace, installs userspace-provided CPUID tables onto a vCPU, derives secondary vCPU state from that CPUID model, and emulates the guest `CPUID` instruction at runtime.

## Important APIs/data structures

- `u32 kvm_cpu_caps[NR_KVM_CPU_CAPS]`: global KVM capability bitmap array, separate from `boot_cpu_data.x86_capability`, used as the authoritative "KVM can virtualize this" mask.
- `bool kvm_is_configuring_cpu_caps`: state guard for capability initialization/finalization helpers in `cpuid.h`.
- `struct cpuid_xstate_sizes` and `xstate_sizes[]`: cached XSAVE subleaf sizes populated by `kvm_init_xstate_sizes()` and consumed by `xstate_required_size()`.
- `kvm_find_cpuid_entry2()`: central lookup helper for userspace-installed `struct kvm_cpuid_entry2` arrays, including the "index not significant" behavior.
- `kvm_vcpu_after_set_cpuid()`: post-processing hook that recomputes guest-visible capabilities, xstate masks, APIC timer mode behavior, GPA limits, PMU state, Hyper-V/Xen state, and MMU-derived reservations after CPUID changes.
- `kvm_set_cpuid()`, `kvm_vcpu_ioctl_set_cpuid()`, `kvm_vcpu_ioctl_set_cpuid2()`, `kvm_vcpu_ioctl_get_cpuid2()`: vCPU-facing ABI handlers for CPUID installation and retrieval.
- `kvm_initialize_cpu_caps()`: bulk initializer for the global capability table using `kvm_cpu_cap_init(...)` and the `F()/EMULATED_F()/PASSTHROUGH_F()/SYNTHESIZED_F()` macro family.
- `struct kvm_cpuid_array`, `get_cpuid_func()`, `__do_cpuid_func()`, `kvm_dev_ioctl_get_cpuid()`: builder path for `KVM_GET_SUPPORTED_CPUID` / `KVM_GET_EMULATED_CPUID`.
- `kvm_cpuid()` and `kvm_emulate_cpuid()`: runtime CPUID query/emulation path used by the emulator and vCPU execution.

## Control flow

- Initialization starts with `kvm_init_xstate_sizes()` and `kvm_initialize_cpu_caps()`. The former snapshots host XSAVE subleaf geometry; the latter computes KVM's supported feature bitmap leaf by leaf, mixing raw host CPUID, kernel feature bits, synthesized mitigations, software-emulated features, and virtualization-specific exclusions.
- Userspace queries supported CPUID through `kvm_dev_ioctl_get_cpuid()`. That allocates a `kvm_cpuid_array`, walks seed leaves (`0`, `0x80000000`, `0xC0000000`, and `KVM_CPUID_SIGNATURE`), expands each class with `get_cpuid_func()`, and emits either host-backed or synthetic leaves via `__do_cpuid_func()` / `__do_cpuid_func_emulated()`.
- Userspace installs a vCPU model through `kvm_vcpu_ioctl_set_cpuid{,2}()`, which copies user memory into `struct kvm_cpuid_entry2` form and hands it to `kvm_set_cpuid()`.
- `kvm_set_cpuid()` swaps the new array into the vCPU before validation so runtime-owned bits can be normalized in place. If the vCPU is no longer allowed to change CPUID, it only accepts byte-for-byte equality with the existing model via `kvm_cpuid_check_equal()`.
- Successful installation runs `kvm_check_cpuid()` for architectural constraints such as allowed canonical address widths and dynamic xfeature enablement, then `kvm_vcpu_after_set_cpuid()` to derive all dependent vCPU state.
- Runtime state changes can invalidate CPUID-derived bits without changing the userspace model. `kvm_update_cpuid_runtime()` refreshes bits like `OSXSAVE`, `APIC`, `MWAIT`, `OSPKE`, and XSAVE buffer sizing when CR4, APIC base, XCR0, or IA32_XSS change.
- Guest `CPUID` execution goes through `kvm_emulate_cpuid()`, which enforces CPUID faulting rules, reads guest `RAX/RCX`, calls `kvm_cpuid()`, writes results back to `RAX/RBX/RCX/RDX`, and advances RIP.
- `kvm_cpuid()` first tries an exact leaf/subleaf match, then optionally falls back to Intel/Centaur max-basic-leaf semantics through `get_out_of_range_cpuid_entry()`. It also applies runtime adjustments for TSX masking, Hyper-V TSC suppression, and Xen TSC leaves before returning.

## Dependencies

- Linux/KVM core types and ABI come from `<linux/kvm_host.h>`, `<linux/uaccess.h>`, `<linux/vmalloc.h>`, and scheduler state via `<linux/sched/stat.h>`.
- Raw host CPU enumeration relies on `<asm/cpuid/api.h>`, `<asm/processor.h>`, `<asm/fpu/xstate.h>`, and `<asm/sgx.h>`.
- Internal KVM collaborators include [`sources/linux/arch/x86/kvm/cpuid.h`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/x86/kvm/cpuid.h), `lapic.h`, `mmu.h`, `pmu.h`, `trace.h`, and `xen.h`.
- Vendor and subsystem callbacks are invoked through helpers such as `kvm_x86_call(vcpu_after_set_cpuid)`, `kvm_pmu_refresh()`, `kvm_mmu_after_set_cpuid()`, `kvm_hv_set_cpuid()`, and optional Hyper-V/Xen hooks behind `CONFIG_KVM_HYPERV` and `CONFIG_KVM_XEN`.

## Integration points

- Userspace VMMs interact with this file through KVM ioctls for supported CPUID discovery and per-vCPU CPUID installation.
- The MMU consumes `maxphyaddr`, reserved GPA masks, and hugepage capability decisions derived here.
- The LAPIC code consumes the TSC deadline timer capability when programming the timer mode mask.
- The guest FPU/xstate code depends on `guest_supported_xcr0`, `guest_supported_xss`, and dynamic xfeature enablement decisions made here.
- The instruction emulator depends on `kvm_cpuid()` and `kvm_emulate_cpuid()` for architecturally correct guest CPUID behavior.
- PMU, Hyper-V, and Xen layers all receive refreshed CPUID state after changes to keep paravirtual and performance-monitoring behavior aligned with the vCPU model.

## Risks

- CPUID is not just a reporting surface here; it drives MMU and FPU invariants. Late or inconsistent updates can desynchronize reserved GPA handling, XSAVE sizing, or intercept decisions.
- The code explicitly rejects post-run CPUID changes unless they are equal, because changing MAXPHYADDR, GBPAGES, AMD/Intel compatibility, or nested state after execution can leave cached MMU state invalid.
- The supported feature table is built with a large macro initializer matrix. Adding a feature in the wrong leaf or with the wrong initializer flavor can silently misclassify passthrough, synthetic, runtime-only, or emulated behavior.
- Runtime-owned bits are rewritten by KVM. Any caller that compares raw userspace CPUID against current vCPU state without normalizing those bits can report false mismatches.
- Vendor-specific semantics matter: Intel-style out-of-range leaf fallback is intentionally skipped for AMD/Hygon guests, and Hyper-V/Xen/KVM hypervisor leaves each have distinct subrange rules.

## Test/build signals

- The file exports internal symbols such as `kvm_cpu_caps`, `kvm_find_cpuid_entry2()`, `kvm_initialize_cpu_caps()`, `kvm_cpuid()`, and `kvm_emulate_cpuid()`, which signals that other KVM x86 units link against this logic directly.
- There are many defensive build/runtime checks: `BUILD_BUG_ON(...)` validates feature-table layout assumptions, `WARN_ON_ONCE(...)` catches impossible vendor/leaf combinations and runtime inconsistencies, and explicit `-E2BIG`, `-EINVAL`, `-ENOMEM`, and `-EFAULT` paths expose ABI validation expectations.
- The presence of `trace_kvm_cpuid(...)` indicates this path is expected to be observable during runtime debugging and performance analysis.
- There are no self-tests in the file; the strongest in-file validation signals are ABI error returns, assertion-style warnings, and the comments documenting compatibility constraints for VMM behavior.
