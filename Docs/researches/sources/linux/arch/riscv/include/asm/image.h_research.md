# Research: sources/linux/arch/riscv/include/asm/image.h

## Purpose
This header provides kernel entry and binary interface support for the RISC-V Linux port, with its visible interface centered on `_ASM_RISCV_IMAGE_H`, `RISCV_IMAGE_MAGIC`, `RISCV_IMAGE_MAGIC2`, `RISCV_IMAGE_FLAG_BE_SHIFT`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Important data shapes include structs `struct riscv_image_header`.
- Notable macros/constants: `_ASM_RISCV_IMAGE_H`, `RISCV_IMAGE_MAGIC`, `RISCV_IMAGE_MAGIC2`, `RISCV_IMAGE_FLAG_BE_SHIFT`, `RISCV_IMAGE_FLAG_BE_MASK`, `RISCV_IMAGE_FLAG_LE`, `RISCV_IMAGE_FLAG_BE`, `__HEAD_FLAG_BE`, `__HEAD_FLAG`, `__HEAD_FLAGS`, `RISCV_HEADER_VERSION_MAJOR`, `RISCV_HEADER_VERSION_MINOR`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  _ASM_RISCV_IMAGE_H, ifdef  CONFIG_CPU_BIG_ENDIAN, ifndef  __ASSEMBLER__.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.
- Important build-time gates: `CONFIG_CPU_BIG_ENDIAN`.

## Integration Points
Integration happens through type contracts like `struct riscv_image_header`; macro-based inclusion sites using `_ASM_RISCV_IMAGE_H`, `RISCV_IMAGE_MAGIC`, `RISCV_IMAGE_MAGIC2`, `RISCV_IMAGE_FLAG_BE_SHIFT`, `RISCV_IMAGE_FLAG_BE_MASK`. In practice this places the file inside the RISC-V kernel entry and binary interface support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_CPU_BIG_ENDIAN`, so cross-config architecture builds matter here.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
