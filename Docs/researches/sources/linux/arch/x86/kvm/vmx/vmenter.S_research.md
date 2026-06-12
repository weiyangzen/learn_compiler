# Research: sources/linux/arch/x86/kvm/vmx/vmenter.S

## Purpose
Implements the low-level VMX guest entry/exit assembly for KVM, including guest GPR save/restore, `VMLAUNCH`/`VMRESUME`, speculation mitigations, unwind annotations, and IRQ-off event-entry trampolines.

## Important APIs/Data Structures
- `__vmx_vcpu_run`: core assembly entry point that runs a VMX vCPU and returns `0` on VM-exit or `1` on VM-fail.
- `VMX_DO_EVENT_IRQOFF`: macro building NMI/interrupt IRQ-off trampolines with synthetic interrupt frames.
- `vmx_do_nmi_irqoff`, `vmx_do_interrupt_irqoff`: assembly wrappers for host-side event handling while VMX is active.
- `vmread_error_trampoline`: compatibility trampoline for inline-asm VMREAD error reporting.
- Uses offsets from `kvm-asm-offsets.h` and run-flag bits from `run_flags.h`.

## Control Flow
- `__vmx_vcpu_run` saves host callee-saved state, updates host RSP in the VMCS, optionally switches `SPEC_CTRL`, loads guest GPRs, applies optional MMIO buffer-clearing mitigations, and selects `VMRESUME` or `VMLAUNCH` based on flags.
- On successful guest entry, control returns to `vmx_vmexit` via VMCS `HOST_RIP`; the code saves guest registers back to the vCPU register array, clears transient register contents, restores host speculation state, and returns the VM-exit/VM-fail status.
- Exception-table fixups route VMX instruction faults to `.Lfixup`/`.Lvmfail`.
- The IRQ-off macros build IRET-compatible frames so host NMI/interrupt handlers can run safely while preserving objtool/unwind correctness.

## Dependencies
- x86 assembly support headers, per-CPU spec-control state, branch-history/RSB mitigation macros, and generated KVM register offsets.
- C helpers such as `vmx_update_host_rsp`, `vmx_spec_ctrl_restore_host`, and `vmread_error_trampoline2`.

## Integration Points
- This is the execution bridge between C-side VMX run preparation and hardware VM entry.
- Consumes `VMX_RUN_*` bits set by C code and cooperates with VMCS `HOST_RIP` setup performed elsewhere in VMX initialization.
- Objtool/unwind metadata (`UNWIND_HINT_*`, `ENDBR`) ties it into modern kernel control-flow validation.

## Risks
- Extremely sensitive to stack layout, calling convention, speculation-mitigation ordering, and VMCS host-state assumptions.
- Comments explicitly forbid returns/indirect branches in some regions to avoid RSB/speculation hazards.
- Any mismatch between register offsets, run flags, or unwind expectations can produce silent corruption or unbootable kernels.

## Test/Build Signals
- Build signals include assembler acceptance, objtool validation, alternative-patching support, and architecture-specific config guards.
- Runtime validation comes from every VMX guest run; failures typically show up as VM-fail returns, bad exits, or speculation-mitigation regressions rather than targeted tests.
