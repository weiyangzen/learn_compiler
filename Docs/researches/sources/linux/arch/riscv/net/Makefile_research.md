# Research: sources/linux/arch/riscv/net/Makefile

## Purpose
This Makefile selects which RISC-V BPF JIT objects are built for the architecture net subtree.

## Important APIs/Data Structures
The meaningful build variables are `obj-$(CONFIG_BPF_JIT)` and the `CONFIG_ARCH_RV64I` conditional. The objects are `bpf_jit_core.o` plus either `bpf_jit_comp64.o` or `bpf_jit_comp32.o`.

## Control Flow
When `CONFIG_BPF_JIT` is enabled, the common JIT core is always built. The Makefile then selects the 64-bit compiler on RV64 builds and the 32-bit compiler otherwise.

## Dependencies
The file depends entirely on Kconfig symbols, especially `CONFIG_BPF_JIT` and `CONFIG_ARCH_RV64I`.

## Integration Points
It connects the RISC-V BPF JIT implementation files into the kernel build and is the point where the architecture width chooses the correct backend.

## Risks
The risk surface is small but important: selecting the wrong compiler object for the target word size would break the JIT at build or runtime.

## Test/Build Signals
The only direct signals are object selection and successful linking of the BPF JIT subsystem for RV32 or RV64 builds.
