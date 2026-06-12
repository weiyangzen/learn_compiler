# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interface.inc

## Purpose
This include file implements the common compiler-inserted TSan memory access callbacks for scalar sizes, PC-qualified accesses, unaligned accesses, vptr tracking, function entry/exit, ignore scopes, and range accesses.

## Important APIs/Data Structures
Implemented APIs include `__tsan_read1/2/4/8/16`, `__tsan_write1/2/4/8/16`, `_pc` variants for 1/2/4/8-byte accesses, `__tsan_unaligned_read2/4/8`, `__tsan_unaligned_write2/4/8`, `__sanitizer_unaligned_load16/32/64`, `__sanitizer_unaligned_store16/32/64`, `__tsan_vptr_update`, `__tsan_vptr_read`, `__tsan_func_entry`, `__tsan_func_exit`, ignore-thread callbacks, and range read/write callbacks.

## Control Flow
The scalar callbacks call `MemoryAccess` or `MemoryAccess16` with `CALLERPC`. PC-qualified variants strip pointer authentication and set `kAccessExternalPC`. Unaligned callbacks call `UnalignedMemoryAccess`. Public sanitizer unaligned load/store functions perform the actual load/store and mark the unaligned access. Vptr update skips reporting if the vptr value is unchanged. Function and range callbacks delegate directly to RTL functions.

## Dependencies
It depends on `sanitizer_ptrauth.h`, `tsan_interface.h`, and `tsan_rtl.h`. It assumes definitions for `ThreadState`, `MemoryAccess`, `MemoryAccessRange`, `FuncEntry`, `FuncExit`, and access flag constants.

## Integration Points
The file is included into TSan runtime builds to provide compiler ABI definitions. It is tightly coupled to `tsan_interface.h` declarations and to compiler instrumentation choices for memory size, PC passing, vptr handling, and unaligned helper lowering.

## Risks
Because it is an include implementation file, duplicate inclusion or mismatch with declarations can create ODR/linkage problems. Access flags must remain consistent with the race detector core. PC stripping is required for accurate symbolization on pointer-authenticated platforms.

## Test/Build Signals
Tests should verify scalar and range race detection, unaligned helpers, vptr race reports, function stack tracking, ignore-thread scopes, and external-PC reporting. Build signals include successful linkage of all compiler-emitted `__tsan_*` symbols.
