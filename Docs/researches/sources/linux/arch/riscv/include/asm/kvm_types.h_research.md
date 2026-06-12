# Research: sources/linux/arch/riscv/include/asm/kvm_types.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `_ASM_RISCV_KVM_TYPES_H`, `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `_ASM_RISCV_KVM_TYPES_H`, `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  _ASM_RISCV_KVM_TYPES_H.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.

## Integration Points
Integration happens through macro-based inclusion sites using `_ASM_RISCV_KVM_TYPES_H`, `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
