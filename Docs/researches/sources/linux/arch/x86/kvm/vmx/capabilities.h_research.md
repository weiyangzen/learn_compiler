# Research: sources/linux/arch/x86/kvm/vmx/capabilities.h

## Purpose
This header centralizes VMX capability state and the inline predicates KVM uses to ask "does this CPU/configuration support feature X?" It converts raw VMX MSR-derived configuration and module settings into backend-friendly helpers used throughout the Intel VMX implementation.

## Important APIs/Data Structures
- Global tunables declared as externs: `enable_vpid`, `flexpriority_enabled`, `enable_ept`, `enable_unrestricted_guest`, `enable_ept_ad_bits`, `enable_cet`, `enable_pml`, and `pt_mode`.
- `struct nested_vmx_msrs`: cached "true" nested-VMX capability MSR values, plus fixed CR0/CR4 masks, VMCS enumeration, and VMFUNC controls for exposing nested virtualization capabilities.
- `struct vmcs_config`: aggregate of host VMX controls (`pin_based_exec_ctrl`, `cpu_based_exec_ctrl`, `cpu_based_2nd_exec_ctrl`, `cpu_based_3rd_exec_ctrl`, `vmexit_ctrl`, `vmentry_ctrl`, `misc`) plus nested capability state.
- `struct vmx_capability`: condensed EPT and VPID capability bitmaps.
- Inline helpers such as `cpu_has_vmx_ept()`, `cpu_has_vmx_vpid()`, `cpu_has_vmx_shadow_vmcs()`, `cpu_has_vmx_intel_pt()`, `vmx_pebs_supported()`, and `ept_caps_to_lpage_level()`.

## Control Flow
Control flow is intentionally shallow: nearly every helper reads a cached control word and returns whether a required bit pattern is present. A few helpers compose multiple conditions:
- `cpu_need_tpr_shadow()` combines TPR-shadow availability with `lapic_in_kernel(vcpu)`.
- `vmx_umip_emulated()` checks host CPU feature absence and a secondary execution-control bit to infer whether KVM is emulating UMIP semantics through VMX descriptor exiting.
- `cpu_has_vmx_shadow_vmcs()` first validates the VMX misc capability that permits writes to read-only shadow fields, then checks the secondary execution-control bit.
- `vmx_pebs_supported()` combines boot CPU capability, PMU capability state, and mediated-PMU policy.
- `ept_caps_to_lpage_level()` maps raw EPT capability bits to the largest usable page size.

## Dependencies
- Includes architecture and KVM headers: `<asm/vmx.h>`, `../lapic.h`, `../x86.h`, `../pmu.h`, and `../cpuid.h`.
- Relies on global state populated elsewhere, especially `vmcs_config`, `vmx_capability`, `kvm_pmu_cap`, `enable_mediated_pmu`, and `boot_cpu_has(...)`.
- Ties directly to VMX control-bit definitions such as `SECONDARY_EXEC_ENABLE_EPT`, `VM_ENTRY_LOAD_IA32_EFER`, and EPT/VPID capability bits from the architecture headers.

## Integration Points
- Consumed broadly by VMX runtime code to decide which controls to set in VMCS, which optimizations to enable, and which nested-VMX capabilities to expose.
- Feeds APICv, EPT, VPID, Intel PT, PEBS, CET, PML, and VMFUNC decision points.
- Supports nested virtualization by carrying both the host's usable control words and the subset virtualized to L1 in `nested_vmx_msrs`.
- Serves as a common contract between low-level VMX setup code and higher-level KVM paths that need capability gating but should not parse raw MSRs themselves.

## Risks
- Because the helpers are inline and widely used, any incorrect bit test can propagate a systemic misconfiguration across the entire VMX backend.
- Some helpers combine hardware capability with policy state; a mismatch between the cached globals and actual VMCS programming could produce subtle guest failures.
- Nested capability data stores only "true" MSRs and synthesizes non-true forms elsewhere, so consumers must respect that abstraction.
- The file assumes capability globals are initialized before use; early or partially initialized access would yield incorrect decisions.

## Test/Build Signals
- Build signal: this header must compile cleanly across feature combinations such as PMU support, Intel PT support, and nested VMX.
- Runtime signal: successful VMX initialization and stable operation of EPT, VPID, APICv, PML, Intel PT, and nested virtualization depend on these predicates matching hardware reality.
- There are no file-local tests; validation is distributed across VMX selftests, nested VMX tests, and general KVM/x86 guest execution.
