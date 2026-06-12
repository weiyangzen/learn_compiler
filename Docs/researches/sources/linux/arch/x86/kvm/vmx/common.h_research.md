# Research: sources/linux/arch/x86/kvm/vmx/common.h

## Purpose
This header provides VMX/VT-common data structures and inline helpers shared across Intel VMX and Intel TDX paths. It concentrates exit-reason decoding, posted-interrupt delivery helpers, TDX-type checks, and EPT-violation translation into common logic used by the VT backend.

## Important APIs/Data Structures
- `union vmx_exit_reason`: bitfield view over the VMX exit-reason word, exposing `basic`, `bus_lock_detected`, `enclave_mode`, `smi_pending_mtf`, `smi_from_vmx_root`, and `failed_vmentry`.
- `struct vcpu_vt`: per-vCPU VT-common state with posted-interrupt descriptor `pi_desc`, wakeup list node, cached exit information (`exit_reason`, `exit_qualification`, `exit_intr_info`), and flags such as `guest_state_loaded` and `emulation_required`.
- `is_td()` / `is_td_vcpu()`: compile-time-gated helpers that identify TDX VMs/vCPUs when `CONFIG_KVM_INTEL_TDX` is enabled, otherwise collapse to `false`.
- `vt_is_tdx_private_gpa()`: interprets a GPA as TDX-private based on KVM's direct/shared address model.
- `__vmx_handle_ept_violation()`: translates EPT violation qualification bits into KVM MMU page-fault error flags and forwards to `kvm_mmu_page_fault(...)`.
- `kvm_vcpu_trigger_posted_interrupt()` and `__vmx_deliver_posted_interrupt()`: implement the common posted-interrupt notification path.
- `vmx_handle_nmi(...)`: declared `noinstr`, indicating an IRQ/NMI-sensitive runtime path defined elsewhere.

## Control Flow
- `__vmx_handle_ept_violation()` builds an MMU fault code step by step from EPT violation bits for read, write, fetch, present/protection, guest-page/final translation, and TDX-private access, then delegates handling to the generic KVM MMU.
- `kvm_vcpu_trigger_posted_interrupt()` branches first on SMP support and vCPU mode. If the target is currently in guest mode and not the running vCPU, it sends the posted-interrupt IPI; otherwise it falls back to waking the vCPU so normal entry code can sync PIR to IRR.
- `__vmx_deliver_posted_interrupt()` avoids duplicate work by returning early if the vector is already present in PIR or if a notification is already pending via `PID.ON`; only then does it trigger delivery.
- TDX detection helpers collapse feature-specific branching in callers so they can share one VT abstraction layer.

## Dependencies
- Includes `<linux/kvm_host.h>`, `<asm/posted_intr.h>`, and local `"mmu.h"`.
- Relies on KVM MMU page-fault constants such as `PFERR_*`, EPT violation bit definitions, APIC posted-interrupt helpers like `pi_test_and_set_pir()`, and vCPU scheduling helpers such as `kvm_get_running_vcpu()` and `kvm_vcpu_wake_up()`.
- Conditional behavior depends on `CONFIG_KVM_INTEL_TDX` and `CONFIG_SMP`.

## Integration Points
- Shared by the VT backend so that both VMX and TDX can reuse exit bookkeeping and type checks.
- The EPT violation helper connects VMX exit handling to the generic KVM MMU fault path.
- Posted-interrupt helpers integrate with APICv/PI hardware acceleration and vCPU run-state transitions.
- `struct vcpu_vt` is the common sub-structure that enables VMX and TDX vCPU objects to expose shared state through a consistent offset/layout.

## Risks
- Posted-interrupt delivery is concurrency-sensitive; memory-ordering assumptions around `PID.ON` and `vcpu->mode` are critical.
- EPT violation translation must remain aligned with KVM's MMU fault semantics, especially for guest-page/final translation and TDX private/shared memory distinctions.
- The `union vmx_exit_reason` bit layout is hardware-defined; any mismatch would break exit decoding.
- Because this file sits on the VMX/TDX boundary, mistakes can affect both backends simultaneously.

## Test/Build Signals
- Build signal: successful compilation under both `CONFIG_KVM_INTEL_TDX=y` and disabled configurations, plus SMP/non-SMP builds.
- Runtime signal: correct nested/TDX-private EPT fault handling and reliable APICv posted-interrupt delivery.
- No direct tests are embedded here; confidence comes from KVM MMU tests, APICv behavior, and TDX-enabled VT execution paths.
