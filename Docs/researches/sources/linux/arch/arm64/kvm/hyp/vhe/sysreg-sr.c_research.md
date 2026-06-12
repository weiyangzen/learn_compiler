# Research: sources/linux/arch/arm64/kvm/hyp/vhe/sysreg-sr.c

## Purpose
This file saves, restores, and switches architectural system-register state for VHE guests and hosts. It covers common host/guest context frames, nested virtual EL2 state, and the early/late sysreg switching done outside the immediate guest entry/exit window.

## Important APIs/Data Structures
- Host/guest save-restore: `sysreg_save_host_state_vhe()`, `sysreg_save_guest_state_vhe()`, `sysreg_restore_host_state_vhe()`, `sysreg_restore_guest_state_vhe()`.
- Load/put switching: `__vcpu_load_switch_sysregs()`, `__vcpu_put_switch_sysregs()`.
- Nested vEL2 helpers: `__sysreg_save_vel2_state()`, `__sysreg_restore_vel2_state()`.
- State lives in `struct kvm_cpu_context` and `vcpu->arch.ctxt`.

## Control Flow
- Host save/restore wrappers call the common-state helpers, while guest save/restore also include the EL2 return state.
- `__vcpu_load_switch_sysregs()` saves host user state, optionally issues `dsb(nsh)` for NV guests, restores 32-bit state and user state, applies MPAM guest state, then restores either vEL2 state or EL1 state depending on the context.
- `__vcpu_put_switch_sysregs()` performs the reverse sequence: save guest EL1/vEL2 state, save guest user state, save 32-bit state, and restore host user state.
- vEL2 save/restore aliases EL1-visible registers into EL2 slots when VHE makes them architecturally shared, with feature-specific handling for `TCR2`, `PIRE0`, `PIR`, `POR`, and `SCTLR2`.

## Dependencies
- Common sysreg helpers come from `<hyp/sysreg-sr.h>`.
- Uses KVM nested virtualization helpers from `<asm/kvm_nested.h>`.
- Uses translation helpers such as `translate_sctlr_el2_to_sctlr_el1()` for non-E2H cases.
- Feature-gated state is controlled by `ctxt_has_tcrx()`, `ctxt_has_s1pie()`, `ctxt_has_s1poe()`, and `ctxt_has_sctlr2()`.

## Integration Points
- Called by `hyp/vhe/switch.c` around every VHE guest entry and host return.
- Interacts with host per-CPU context storage via `host_data_ptr(host_ctxt)`.
- Bridges common context save/restore code with VHE-specific architectural aliasing.

## Risks
- The file handles multiple architectural views of the same registers; mistakes in VHE vs nVHE translation would silently corrupt guest state.
- NV guests can transition between vEL1 and vEL2 without a host context switch, which is why the explicit `dsb(nsh)` exists.
- Optional features (`TCR2`, MPAM, `SCTLR2`) create configuration-dependent state coverage.

## Test/Build Signals
- `NOKPROBE_SYMBOL()` on the public save/restore functions marks them as low-level context-switch primitives.
- Compile-time integration depends on the presence of many helper macros and translation functions from shared hyp headers.
