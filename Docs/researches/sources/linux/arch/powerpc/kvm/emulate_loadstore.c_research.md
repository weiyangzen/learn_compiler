# Research: sources/linux/arch/powerpc/kvm/emulate_loadstore.c

## Purpose
Implements software emulation for guest load/store instructions that target MMIO or otherwise require KVM mediation, including scalar, floating-point, VMX, and VSX forms.

## Important APIs/Data Structures
The only exported entry point is `kvmppc_emulate_loadstore()`. It uses `struct instruction_op` from `analyse_instr()`, sets `vcpu->arch.mmio_*` bookkeeping fields to describe deferred MMIO completion, and relies on helper families such as `kvmppc_handle_load()`, `kvmppc_handle_store()`, `kvmppc_handle_vsx_load/store()`, and `kvmppc_handle_vmx_load/store()`.

## Control Flow
The function fetches the last instruction, clears previous MMIO-copy bookkeeping, decodes the instruction with `analyse_instr()`, then dispatches on the decoded type. Scalar loads/stores call the generic handlers and optionally update base registers for update-form instructions. FP, VSX, and VMX cases first validate MSR enable bits and may force `giveup_ext()` so architectural register state is current in memory. Vector paths compute alignment, element size, copy count, and lane offset so repeated MMIO completions can fill or drain the right register fragments. Cache-management ops are treated as no-ops because host DMA coherence rules differ from physical e500 behavior.

## Dependencies
Depends on generic KVM host definitions, PowerPC single-step/decoder support, `timing.h`, and `trace.h`. It also depends heavily on helper code in `powerpc.c` for the actual MMIO read/write and repeated VSX/VMX completion machinery.

## Integration Points
`powerpc.c:kvmppc_emulate_mmio()` uses this file as the first-stage decoder for MMIO exits. The subarch `giveup_ext` hooks, generic MMIO bus helpers, and deferred `vcpu->mmio_needed` completion path in `kvm_arch_vcpu_ioctl_run()` all depend on the bookkeeping this file sets up.

## Risks
The repeated-copy state for VSX/VMX loads and stores is easy to desynchronize if copy counts, offsets, or alignment rules are wrong. Incorrect MSR-unavailable handling would inject the wrong exception or read stale extended-register state. The decoder deliberately does not emulate some cache-inhibited or string/multiple instructions, so unsupported accesses must fail cleanly and be surfaced correctly upstream.

## Test/Build Signals
The main runtime signal is `trace_kvm_ppc_instr()` with the emulation result. Validation should include update-form addressing, sign extension, endian-sensitive MMIO, FP unavailable exceptions, and multi-step VSX/VMX MMIO sequences that re-enter userspace before completion.
