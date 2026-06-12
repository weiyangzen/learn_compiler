# Research: sources/llvm-project/compiler-rt/lib/orc/macho_tlv.arm64.S

## Purpose

`macho_tlv.arm64.S` provides the arm64 MachO thread-local-variable access trampoline for ORC-managed TLVs. It preserves register state while calling the C++ TLV address helper.

## Important APIs and Data Structures

The exported symbol is `___orc_rt_macho_tlv_get_addr` on arm64/AArch64. It calls `___orc_rt_macho_tlv_get_addr_impl`.

## Control Flow

The stub allocates a large register save area, saves general-purpose and SIMD registers, branches to the MachO TLV helper with the incoming descriptor, restores all saved registers, deallocates the stack area, and returns the TLV address in `x0`.

## Dependencies

The file depends on arm64 assembly syntax, the Darwin/MachO symbol spelling convention, and the TLV helper in `macho_platform.cpp`.

## Integration Points

Generated MachO arm64 TLV descriptors can target this symbol to lazily resolve ORC runtime thread-local storage through the platform TLV manager.

## Risks

ABI transparency depends on complete register preservation and correct stack sizing/alignment. The helper symbol uses Darwin's leading-underscore C symbol convention. There is no fast path for repeated accesses.

## Test and Build Signals

Build signals are successful assembly on arm64/AArch64 MachO targets. Runtime signals include correct TLV addresses per thread and no observable register clobbering across TLV access.
