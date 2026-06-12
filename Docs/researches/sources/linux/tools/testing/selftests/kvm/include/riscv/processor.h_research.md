# Research: sources/linux/tools/testing/selftests/kvm/include/riscv/processor.h

## Purpose
Provides RISC-V guest processor support for KVM selftests, including KVM one-reg encodings, ISA/SBI feature probes, exception state, vector installation, page-table constants, and interrupt controls.

## Important APIs/data structures
`RISCV_*_REG()` macros, `__vcpu_has_ext()`, `__vcpu_has_isa_ext()`, `__vcpu_has_sbi_ext()`, `struct pt_regs`, vector counts, exception/interrupt handler APIs, Sv page-table masks, and `riscv64_get_satp_mode()`.

## Control flow
Tests query KVM register-backed features, initialize vector tables, install handlers, and manipulate supervisor interrupt enable bits.

## Dependencies
Includes RISC-V CSR headers, VDSO processor helpers, and `kvm_util.h`.

## Integration points
Implements architecture contracts for VM/vCPU setup, page-table handling, and guest exception routing used by common KVM tests.

## Risks
Register IDs encode type, subtype, index, and size; wrong size or subtype makes KVM one-reg ioctls fail. Page-table constants assume 64-bit RISC-V.

## Test/build signals
The common header explicitly rejects RISC-V 32-bit elsewhere; runtime feature probes should gate tests before using optional ISA/SBI support.
