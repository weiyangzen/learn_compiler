# Research: sources/gcc/libgo/runtime/aeshash.c

## Purpose
This file implements the accelerated `runtime.aeshashbody` routine used for hashing byte sequences with AES-based mixing on supported CPUs.

## Important APIs/Data Structures
The main API is `aeshashbody(void *p, uintptr seed, uintptr size, Slice aeskeysched)`. Internally it uses architecture intrinsics such as x86 SSE/AES vector types (`__m128i`) and, in other conditional sections, architecture-specific AES or vector support. The `aeskeysched` slice holds per-process seed material used to derive per-block round state.

## Control Flow
The implementation is heavily stratified by compile-time target features and input length. On supported x86 builds it initializes one or more AES round seeds from the caller seed and `aeskeysched`, then follows specialized paths for tiny inputs, medium inputs, and long inputs, taking care around page boundaries for sub-16-byte loads and folding multiple lanes together after repeated AES rounds. Other target-specific sections provide analogous accelerated implementations, while unsupported builds fall back to alternate code paths elsewhere in the file.

## Dependencies
It depends on runtime type definitions, compiler intrinsic headers, target-feature macros, and the Go runtime’s decision to call this symbol only when the CPU really supports the required instructions.

## Integration Points
This is a low-level hash primitive used by libgo runtime hashing paths, particularly for strings or byte sequences where AES-based hashing improves performance and consistency with the gc toolchain’s behavior.

## Risks
The file is performance critical and full of architecture-specific edge handling, so small mistakes can produce silent hash mismatches or crashes near page boundaries. It is also tightly coupled to target-feature probing: if the runtime dispatch is wrong, illegal instructions will occur.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
