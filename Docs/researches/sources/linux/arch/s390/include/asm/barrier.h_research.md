# Research: sources/linux/arch/s390/include/asm/barrier.h

## Purpose
Defines the memory-barrier and speculation-control operations for s390. These macros are the architecture’s promise about ordering semantics to the rest of the kernel.

## Important APIs/Data Structures
- `__ASM_BARRIER_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `__ASM_BCR_SERIALIZE`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `__mb`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `__rmb`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `__wmb`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `__dma_rmb`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<asm/march.h>`, `<asm-generic/barrier.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is purely through inclusion: other compilation units include this header to pick up architecture constants or build annotations.

## Risks
- Inline asm and ordering primitives must preserve exact architecture semantics; subtle changes can break lock-free callers in ways tests rarely isolate.
- These interfaces are consumed widely, so even source-compatible macro changes can alter code generation or memory ordering across the kernel.
- Many helpers are header-only, which shifts most validation to compile/runtime behavior rather than a single linkable unit.

## Test/Build Signals
Compile-time signal is the macro surface, especially `__ASM_BARRIER_H`, `__ASM_BCR_SERIALIZE`, `__mb`, `__rmb`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
