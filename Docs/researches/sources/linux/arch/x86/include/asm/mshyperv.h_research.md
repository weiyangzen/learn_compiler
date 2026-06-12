# Research: sources/linux/arch/x86/include/asm/mshyperv.h

## Purpose
Provides the x86 Hyper-V integration layer, including hypercall wrappers, assist-page access, guest-mapping flush hooks, Hyper-V MSI routing helpers, confidential-VM support, and VTL return-context types.

## Important APIs/Data Structures
- `hv_do_hypercall()`, `_hv_do_fast_hypercall8()`, `_hv_do_fast_hypercall16()`, and their public wrappers are the main hypercall entry points.
- `hv_get_vp_assist_page()`, `hyperv_init()`, `hyperv_flush_guest_mapping()`, `hyperv_flush_guest_mapping_range()`, `hv_map_msi_interrupt()`, `hv_map_ioapic_interrupt()`, and `hv_unmap_ioapic_interrupt()` expose the major runtime services.
- `hv_ghcb_negotiate_protocol()`, `hv_snp_boot_ap()`, `hv_vtom_init()`, `hv_ivm_msr_read()`, and `hv_ivm_msr_write()` cover confidential-VM and isolation-related integration.
- `struct mshv_vtl_cpu_context` plus the `mshv_vtl_return_*` hooks define the CPU context handoff surface for Hyper-V VTL mode.

## Control Flow
- On 64-bit Hyper-V builds, hypercalls are routed through a `DECLARE_STATIC_CALL(hv_hypercall, ...)` dispatch that can swap between standard, SNP, and TDX backends.
- On 32-bit builds, the hypercall wrappers emit explicit `CALL_NOSPEC` assembly and manually split 64-bit parameters across registers.
- Much of the surface is compile-time stubbed when `CONFIG_HYPERV` is absent, and smaller sub-features are further gated by `CONFIG_AMD_MEM_ENCRYPT`, `CONFIG_INTEL_TDX_GUEST`, and `CONFIG_HYPERV_VTL_MODE`.

## Dependencies
- Depends on NMI, MSI, I/O, static calls, nospec helpers, MSR access, Hyper-V protocol headers, and FPU state types.
- The confidential-VM pieces intersect directly with the x86 memory-encryption and isolation stack.

## Integration Points
- This header links x86 core code with Hyper-V clocking, interrupt routing, SynIC/VP assist state, guest-mapping shootdowns, crash handling, and VTL transitions.
- It is also consumed by KVM-on-Hyper-V and confidential-VM support that need Hyper-V-specific MSR and hypercall semantics.

## Risks
- Hypercall calling conventions are rigid and architecture-specific. Any register or GPA translation mistake produces immediate host/guest communication failures.
- The header spans multiple deployment models: plain Hyper-V guests, Hyper-V root partitions, SNP/TDX guests, and VTL mode. That makes config interactions and stubs a major correctness risk.

## Test/Build Signals
- Important build signals are `CONFIG_HYPERV`, `CONFIG_AMD_MEM_ENCRYPT`, `CONFIG_INTEL_TDX_GUEST`, `CONFIG_MSHV_ROOT`, `CONFIG_CRASH_DUMP`, and `CONFIG_HYPERV_VTL_MODE`.
- The presence of explicit MSI-domain creation, assist-page access, and guest-mapping flush hooks indicates this header is exercised during both boot-time Hyper-V setup and high-frequency runtime operations.
