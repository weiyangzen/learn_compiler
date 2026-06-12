# Research: sources/linux/arch/arm64/kvm/emulate-nested.c

## Purpose
This file implements ARM64 KVM nested-virtualization trap triage and exception reinjection. It decides whether trapped sysreg, debug, SMC, ERET, IRQ, SEA, and SError events should be handled by KVM itself or forwarded into a guest hypervisor running at virtual EL2.

## Important APIs/Data Structures
- `enum trap_behaviour` encodes local handling versus read/write forwarding and the special host-EL0 forwarding case.
- `struct trap_bits`, `enum cgt_group_id`, `union trap_config`, and `struct encoding_to_trap_config` model coarse-grained traps, fine-grained traps, polarity, filters, and sysreg table indices.
- `sr_forward_xa` is the xarray that maps architectural sysreg encodings to packed trap metadata.
- Key entry points are `populate_nv_trap_config()`, `populate_sysreg_config()`, `triage_sysreg_trap()`, `forward_smc_trap()`, `forward_debug_exception()`, `kvm_emulate_nested_eret()`, and the `kvm_inject_nested_*()` helpers.

## Control Flow
- Boot-time init populates `sr_forward_xa` from `encoding_to_cgt[]`, `encoding_to_fgt[]`, and the main sysreg descriptor table, while validating duplicate encodings and illegal FGT masks.
- Runtime sysreg handling starts in `triage_sysreg_trap()`: decode ESR, load the packed trap config, reject forbidden FGT-controlled features with `UNDEF`, optionally evaluate nested trap state, and either inject a nested sync exception or return a sysreg table index for local emulation.
- Trap forwarding combines FGT register bits and coarse control evaluation via `compute_trap_behaviour()`, including recursive composite controls and complex callbacks for timer, CPTR, and PMU corner cases.
- Nested exception delivery goes through `kvm_inject_nested()`, which either directly pends an EL2 exception or performs a put/adjust/load sequence when switching between EL1 and EL2 virtual contexts.
- `kvm_emulate_nested_eret()` validates SPSR, handles authenticated `ERETAA/ERETAB`, performs context transition through `kvm_arch_vcpu_put/load()`, and updates PMU state after a nested return.

## Dependencies
- Uses core KVM ARM sysreg helpers from `asm/kvm_emulate.h`, nested state helpers from `asm/kvm_nested.h`, and PC adjustment from `hyp/include/hyp/adjust_pc.h`.
- Relies on PMU helpers such as `kvm_pmu_counter_is_hyp()` and `kvm_pmu_nested_transition()`.
- Emits tracepoints such as `trace_kvm_forward_sysreg_trap`, `trace_kvm_nested_eret`, and `trace_kvm_inject_nested_exception`.

## Integration Points
- `handle_exit.c` calls `forward_smc_trap()`, `forward_debug_exception()`, `kvm_emulate_nested_eret()`, and `kvm_inject_nested_sync()`.
- Sysreg emulation depends on `triage_sysreg_trap()` returning either a forwarding decision or a concrete sysreg descriptor index.
- Hypervisor context-switch code depends on the exception-pending state set by `kvm_inject_nested_*()` being consumed by `__kvm_adjust_pc()`.

## Risks
- The packed `trap_config` layout is dense and easy to corrupt if bit allocations or enum ranges change.
- Composite coarse controls and negative-polarity FGT checks are subtle; regressions can silently misroute traps between KVM and L1.
- `kvm_emulate_nested_eret()` depends on precise put/load ordering. Reordering can break timer, PMU, or translation-regime transitions.
- Unsupported or duplicate sysreg encodings are only caught if init-time population paths run and remain exhaustive.

## Test/Build Signals
- Strong build-time guards exist through `BUILD_BUG_ON()` for trap bit widths and table assumptions.
- Init-time validation logs duplicate encodings, bad masks, and recursive composite controls, then tears down the xarray on failure.
- Runtime diagnostics include `WARN_ONCE`, `KVM_BUG_ON`, and tracepoints, but there are no selftests in this file; confidence depends on nested KVM and sysreg trap exercise elsewhere.
