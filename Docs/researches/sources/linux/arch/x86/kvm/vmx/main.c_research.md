# Research: sources/linux/arch/x86/kvm/vmx/main.c

## Purpose
This file is the VT backend composition layer that wires Intel VMX and Intel TDX into KVM's `kvm_x86_ops` interface. It builds a single runtime operations table, provides wrapper functions that dispatch per-VM or per-vCPU behavior to either VMX or TDX, and owns VT module initialization/teardown.

## Important APIs/Data Structures
- Wrapper functions prefixed `vt_...`: these are the dominant API surface inside the file and cover VM lifecycle, vCPU lifecycle, register/segment access, interrupt injection, MMU/TLB handling, APIC virtualization, MSR emulation, SMM, Hyper-V timer support, memory-encryption ioctls, and more.
- `struct kvm_x86_ops vt_x86_ops __initdata`: the main KVM x86 backend vtable populated with wrapper callbacks and a few direct VMX helpers.
- `struct kvm_x86_init_ops vt_init_ops __initdata`: initialization-time registration structure pointing KVM to VT hardware setup and PMU operations.
- `VMX_REQUIRED_APICV_INHIBITS`: bitmap of APICv inhibit reasons that the VT backend requires KVM core to honor.
- Module entry/exit points: `vt_init()` and `vt_exit()`.
- Compile-time aliases:
  - With `CONFIG_KVM_INTEL_TDX`, `vt_op(name)` resolves to `vt_##name`.
  - Without TDX support, `vt_op(name)` resolves directly to `vmx_##name`, collapsing the wrapper layer.

## Control Flow
- The file is dominated by pattern-based dispatch. Most `vt_*` functions first test `is_td(kvm)` or `is_td_vcpu(vcpu)` and then either:
  - call the TDX implementation,
  - call the VMX implementation, or
  - return a TDX-specific fixed value when the concept is unsupported for TDX.
- Some wrappers encode policy rather than simple dispatch:
  - `vt_update_cpu_dirty_logging()` rejects TDX because basic TDX does not support PML.
  - `vt_recalc_intercepts()` is a no-op for TDX because instruction/MSR interception is handled via TDVMCALL semantics instead of VMM-configurable exits.
  - `vt_check_emulate_instruction()` forces `X86EMUL_RETRY_INSTR` for TDX MMIO emulation so the guest retries and receives `#VE`.
  - Several getters (`vt_get_segment`, `vt_get_idt`, `vt_get_gdt`, `vt_get_rflags`, etc.) return zeroed data for TDX because KVM cannot directly inspect protected guest state.
  - Interrupt and NMI helpers distinguish between "unsupported to configure" and "always logically allowed" semantics under TDX.
- `vt_x86_ops` assembles the full KVM backend from these wrappers plus selected direct helpers such as `vmx_get_feature_msr`, `vmx_skip_emulated_instruction`, and `vmx_handle_exit_irqoff`.
- `vt_init()` initializes VMX first, computes the max vCPU size/alignment across VMX and optional TDX, advertises `KVM_X86_TDX_VM` when enabled, and only then calls `kvm_init(...)` so `/dev/kvm` is exposed after backend setup is ready.
- `vt_exit()` tears down in reverse order through `kvm_exit()` and `vmx_exit()`.

## Dependencies
- Includes `"x86_ops.h"`, `"vmx.h"`, `"mmu.h"`, `"nested.h"`, `"pmu.h"`, `"posted_intr.h"`, `"tdx.h"`, and `"tdx_arch.h"`, plus `<linux/moduleparam.h>`.
- Under `CONFIG_KVM_INTEL_TDX`, depends heavily on the TDX backend for VM/vCPU operations, MMU handling, interrupt semantics, and memory-encryption ioctls.
- Otherwise it degenerates to a thin aliasing layer over the VMX backend.
- Uses KVM core types and callbacks from `struct kvm_x86_ops`, APICv helpers such as `pi_apicv_pre_state_restore`, and VMX capability predicates like `cpu_has_vmx_wbinvd_exit`.

## Integration Points
- This is the central registration point where the Intel VT backend plugs into generic KVM/x86.
- It integrates VMX nested virtualization by assigning `.nested_ops = &vmx_nested_ops`.
- It integrates PMU support via `.pmu_ops = &intel_pmu_ops`.
- It integrates APICv/posted interrupts through callbacks like `.sync_pir_to_irr`, `.deliver_interrupt`, `.pi_update_irte`, and `.pi_start_bypass`.
- It integrates TDX memory-encryption control through `.mem_enc_ioctl`, `.vcpu_mem_enc_ioctl`, `.vcpu_mem_enc_unlocked_ioctl`, and `.gmem_max_mapping_level`.
- Module init/exit functions integrate the backend with Linux's module lifecycle.

## Risks
- The wrapper layer is broad, so semantic drift between VMX and TDX backends is a maintenance risk; each new backend capability must be reflected here correctly.
- Returning neutral defaults for TDX getters is necessary for confidentiality but can hide accidental caller assumptions if not covered by tests.
- The operations table is effectively KVM's contract with the backend; a wrong function pointer can break large areas of guest execution.
- Initialization ordering is critical because `/dev/kvm` becomes visible only after `kvm_init(...)`; incomplete VT setup before that point would expose a broken backend.
- APICv, SMM, nested virtualization, and TDX-specific behaviors are all configured here, so regressions can span multiple feature domains.

## Test/Build Signals
- Build signal: this file must compile with and without `CONFIG_KVM_INTEL_TDX`, and with feature combinations such as `CONFIG_KVM_SMM` and `CONFIG_X86_64`.
- Runtime signal: successful module initialization, correct VMX-only behavior on non-TDX VMs, and correct TDX restrictions/dispatch on TDX VMs all depend on this file.
- Integration-level tests for guest boot, interrupts, nested VMX, APICv, TDX VM creation, and memory-encryption ioctls provide the real validation; there are no file-local self-tests.
