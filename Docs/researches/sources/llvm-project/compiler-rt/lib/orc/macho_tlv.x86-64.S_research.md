# Research: sources/llvm-project/compiler-rt/lib/orc/macho_tlv.x86-64.S

## Purpose

`macho_tlv.x86-64.S` implements the x86-64 MachO TLV access trampoline for ORC-managed thread-local variables. It saves caller-visible register state, calls the C++ helper, and returns the address in `%rax`.

## Important APIs and Data Structures

The exported symbol is `___orc_rt_macho_tlv_get_addr` on x86-64. It calls `___orc_rt_macho_tlv_get_addr_impl`.

## Control Flow

The function sets up a frame, reserves a 512-byte save area, stores GPRs and XMM registers, calls the MachO TLV helper, restores the saved state, tears down the frame, and returns to the generated access sequence.

## Dependencies

The file depends on x86-64 AT&T assembly syntax, SSE save/restore instructions, Darwin symbol naming, and the helper implemented in `macho_platform.cpp`.

## Integration Points

MachO x86-64 JITed code uses this trampoline from TLV descriptors to reach the runtime TLV manager and obtain per-thread instances of registered thread-data sections.

## Risks

Stack alignment and register preservation are ABI-critical. The save set must cover registers assumed live across TLV calls. The helper path is always used because no repeat-access fast path is implemented.

## Test and Build Signals

Build signals are successful x86-64 MachO assembly. Runtime signals include correct TLV values, separate per-thread storage, and no register corruption around TLV accesses.
