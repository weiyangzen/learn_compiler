# Research: sources/linux/arch/x86/kvm/vmx/pmu_intel.h

## Purpose
Declares the VMX Intel PMU/LBR helpers shared across the VMX PMU implementation and other VMX code, and defines the small per-vCPU LBR descriptor used to track guest LBR virtualization state.

## Important APIs/Data Structures
- `vcpu_get_perf_capabilities()`: returns guest `IA32_PERF_CAPABILITIES` only when `PDCM` is exposed.
- `fw_writes_is_enabled()`: convenience check for full-width PMU writes.
- `intel_pmu_lbr_is_enabled()`, `intel_pmu_create_guest_lbr_event()`: external LBR hooks.
- `struct lbr_desc`: contains guest-visible `struct x86_pmu_lbr`, optional backing `perf_event`, and `msr_passthrough` state.
- `vmx_lbr_caps`: external host-derived LBR capability template.

## Control Flow
- The inline helpers are read-only capability gates used by `pmu_intel.c` to validate PMU features and firmware write support.
- `struct lbr_desc` is populated during PMU refresh and consumed later by MSR intercept and guest-entry paths.

## Dependencies
- `linux/kvm_host.h` for `struct kvm_vcpu`.
- `cpuid.h` for guest capability predicates.
- Host perf data types through the forward use of `struct perf_event`.

## Integration Points
- Included by `pmu_intel.c` and VMX code that needs to know whether guest LBR state exists or whether full-width PMU writes are legal.
- The `lbr_desc` layout is tied directly to `struct vcpu_vmx`.

## Risks
- Capability helpers depend on guest CPUID exposure being kept consistent with `perf_capabilities`; if those drift, PMU MSR validation becomes inconsistent.
- `lbr_desc.event` is host-resource-backed state, so lifetime bugs would leak perf events or desynchronize intercept state.

## Test/Build Signals
- The header is small but critical: if included state does not match `struct vcpu_vmx` usage, VMX build breaks immediately.
- Runtime validation comes indirectly from LBR enablement and PMU MSR emulation paths.
