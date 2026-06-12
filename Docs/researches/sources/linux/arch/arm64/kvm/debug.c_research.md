# Research: sources/linux/arch/arm64/kvm/debug.c

## Purpose
This file manages arm64 KVM debug and tracing state at the guest/host boundary. It configures `MDCR_EL2` trapping, snapshots host debug capabilities, arbitrates ownership of breakpoint/watchpoint state between host and guest, handles guest single-step emulation and OS Lock changes, and controls TRBE/TRF-related host tracing settings while guests run.

## Important APIs/data structures
- `kvm_arm_setup_mdcr_el2()` builds `vcpu->arch.mdcr_el2`, enabling traps for PMU, debug ROM, OS registers, statistical profiling, trace filtering, and trace buffers, plus debug exception routing when userspace guest debugging is active.
- `kvm_init_host_debug_data()` populates per-CPU host debug metadata such as PMU counter count, number of BRPs/WRPs, and flags like `HAS_SPE`, `HAS_BRBE`, `HAS_TRBE`, and `EL1_TRACING_CONFIGURED`.
- `setup_external_mdscr()` derives `vcpu->arch.external_mdscr_el1` from guest `MDSCR_EL1` plus userspace single-step / hardware-debug requests.
- Main runtime entrypoints are `kvm_vcpu_load_debug()`, `kvm_vcpu_put_debug()`, `kvm_debug_set_guest_ownership()`, `kvm_debug_handle_oslar()`, `kvm_enable_trbe()`, `kvm_disable_trbe()`, and `kvm_tracing_set_el1_configuration()`.
- Ownership state is tracked through `vcpu->arch.debug_owner` with modes such as host-owned, guest-owned, or free, and through vCPU flags like `GUEST_SS_ACTIVE_PENDING` and `HOST_SS_ACTIVE_PENDING`.

## Control flow
- `kvm_init_host_debug_data()` runs as part of CPU/hyp context initialization. It reads `ID_AA64DFR0_EL1`, PMCR, PMBIDR, and optionally TRBIDR to establish what the host can actually support or preserve across guest execution.
- On systems running VHE, `kvm_debug_init_vhe()` clears `PMSCR_EL1` SPE enable bits because they reset to unknown values and host EL2 runs with more direct ownership of EL1 state.
- `kvm_vcpu_load_debug()` executes before guest entry. It snapshots host `MDCR_EL2` on VHE, decides whether debug registers are host-owned, guest-owned, or unused, prepares an external `MDSCR_EL1` image when userspace debugging or OS Lock emulation require host ownership, steals/restores the guest single-step state machine as needed, and then programs trap policy through `kvm_arm_setup_mdcr_el2()`.
- `kvm_vcpu_put_debug()` runs on guest exit. It restores host `MDCR_EL2` for VHE and, when single-step debugging is active, captures the host’s software-step state and restores the guest’s pending step state before returning toward userspace.
- `kvm_debug_set_guest_ownership()` is called after a trapped guest breakpoint/watchpoint access. Unless host ownership has higher priority, it flips ownership to the guest and recomputes `MDCR_EL2`.
- `kvm_debug_handle_oslar()` updates the virtual OS Lock bit in `OSLSR_EL1` and forces a put/load cycle so the new ownership/trap configuration is applied immediately.
- TRBE and tracing helpers guard access with `skip_trbe_access()`, which rejects unsafe contexts such as preemptible sections, protected KVM, or pre-init use. `kvm_tracing_set_el1_configuration()` either writes `TRFCR_EL12` directly on VHE or stores desired host-side state for nVHE restoration logic.

## Dependencies
- Generic KVM core types from `linux/kvm_host.h`.
- Arm debug/perf register definitions from `asm/debug-monitors.h`, `asm/arm_pmuv3.h`, `asm/kvm_arm.h`, `asm/kvm_asm.h`, and `asm/kvm_emulate.h`.
- Host capability storage/accessors such as `host_data_ptr()`, `host_data_set_flag()`, `host_data_test_flag()`, and helpers like `kvm_guest_owns_debug_regs()`, `kvm_host_owns_debug_regs()`, and `kvm_nested_setup_mdcr_el2()`.
- Protected-KVM and VHE branching depends on `is_protected_kvm_enabled()` and `has_vhe()`.

## Integration points
- `arm.c` calls `kvm_init_host_debug_data()` during per-CPU hyp init, `kvm_debug_init_vhe()` during VHE feature init, and `kvm_vcpu_load_debug()` / `kvm_vcpu_put_debug()` on every guest entry/exit.
- Userspace guest debugging flows through `vcpu->guest_debug`, making this file the bridge from KVM guest-debug ioctls to architectural debug behavior.
- Nested virtualization integrates through `kvm_nested_setup_mdcr_el2()`, allowing L2 execution to inherit the correct EL2 debug trap policy.
- Exported TRBE/tracing helpers are available to other KVM components that need to coordinate host tracing around guest execution.

## Risks
- Debug-state ownership is delicate. Incorrect transitions between host-owned and guest-owned breakpoint/watchpoint registers can lose host debugger state or expose host facilities to the guest.
- Single-step handling mutates CPSR software-step bits and tracks pending host/guest state separately; mistakes here can manifest as spurious debug exceptions or missed steps that are hard to diagnose.
- `skip_trbe_access()` intentionally refuses some contexts. Callers that assume tracing state always applies may silently get no-op behavior on protected KVM or before KVM init.
- VHE and nVHE paths differ materially in where state is stored and restored, so changes must preserve both direct-sysreg and host-data-buffered behavior.

## Test/build signals
- The file uses `WARN_ON_ONCE(preemptible())` in `skip_trbe_access()` to catch invalid calling contexts.
- Feature gating is explicit through runtime checks on DFR fields, TRBIDR/PMBIDR properties, VHE presence, and protected-KVM state.
- Exported symbols `kvm_enable_trbe`, `kvm_disable_trbe`, and `kvm_tracing_set_el1_configuration` provide externally observable entrypoints for integration testing.
- A practical runtime signal is whether `vcpu->arch.mdcr_el2` and `external_mdscr_el1` change as expected when toggling userspace single-step, hardware breakpoint use, OS Lock state, or nested execution.
