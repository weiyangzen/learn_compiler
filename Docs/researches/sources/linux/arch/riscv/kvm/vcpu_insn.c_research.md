# Research: sources/linux/arch/riscv/kvm/vcpu_insn.c

## Purpose
Provides in-kernel emulation for virtual instructions and MMIO accesses taken by guest VCPUs, including CSR trapping, WFI/WRS handling, and instruction decoding for load/store MMIO exits.

## Important APIs/Data Structures
- `struct insn_func` and `struct csr_func`: dispatch tables for trapped instructions and CSR classes.
- Trap helpers: `truly_illegal_insn()` and `truly_virtual_insn()`.
- Guest wait/spin behavior: `kvm_riscv_vcpu_wfi()`, `wfi_insn()`, `wrs_insn()`.
- CSR path: `csr_insn()` and `kvm_riscv_vcpu_csr_return()`.
- MMIO path: `kvm_riscv_vcpu_mmio_load()`, `mmio_store()`, `mmio_return()`.

## Control Flow
- Virtual instruction handling reconstructs or rereads the trapped instruction, rejects unsupported compressed forms, and dispatches `SYSTEM` opcode instructions through a function table.
- CSR emulation first records decode metadata in `kvm_run`, tries in-kernel handlers such as AIA and seed CSR support, and otherwise exits to userspace with `KVM_EXIT_RISCV_CSR`.
- MMIO load/store paths decode the trapped instruction or transformed `htinst`, determine width/alignment, populate `kvm_run->mmio`, and either complete the I/O in-kernel through the KVM MMIO bus or exit to userspace.
- Return handlers write the emulated result back to guest registers and advance `sepc`.

## Dependencies
- Uses trap redirection from `vcpu_exit.c`, AIA CSR helpers, KVM MMIO bus APIs, and instruction decode macros from `asm/insn.h`.

## Integration Points
- `vcpu_exit.c` calls `kvm_riscv_vcpu_virtual_insn()` and the MMIO helpers.
- `vcpu.c` resumes from `KVM_EXIT_MMIO` and `KVM_EXIT_RISCV_CSR` through the return handlers here.

## Risks
- Instruction decode covers many transformed and reread cases; mismatches between `htinst` semantics and software decode can mis-emulate guest accesses.
- Return-handled flags prevent double completion; missing or incorrect state resets would corrupt guest registers or PC.

## Test/Build Signals
- Runtime exit reasons and per-VCPU stats (`mmio_exit_*`, `csr_exit_*`, `wfi_exit_stat`, `wrs_exit_stat`) provide observability.
- Error returns like `-EOPNOTSUPP` and `-EIO` surface decoding/alignment gaps.
