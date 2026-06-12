# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/x86_64/MachRegisterStatesX86_64.h

## Purpose

This header provides local x86_64 Mach register flavor constants and register-state structure definitions used by debugserver. It models general-purpose, floating-point, AVX, AVX512F, exception, and debug-register states in fixed-width C structs.

## Important APIs and Data Structures

- Flavor constants define the Mach state IDs consumed by `thread_get_state` and `thread_set_state`: `__x86_64_THREAD_STATE`, `__x86_64_FLOAT_STATE`, `__x86_64_EXCEPTION_STATE`, `__x86_64_DEBUG_STATE`, `__x86_64_AVX_STATE`, `__x86_64_AVX512F_STATE`, and `__x86_64_THREAD_FULL_STATE`.
- `__x86_64_thread_state_t` contains 64-bit GPRs, `rip`, `rflags`, segment selectors, and `gsbase`.
- Floating-point support is decomposed into bitfield control/status structs, MM/ST registers, XMM registers, and full state structs.
- `__x86_64_avx_state_t` extends the base FPU layout with YMM high halves.
- `__x86_64_avx512f_state_t` extends the AVX layout with opmask registers, ZMM high parts for registers 0-15, and full ZMM16-ZMM31 registers.
- `__x86_64_exception_state_t` carries trap number, error code, and fault address.
- `__x86_64_debug_state_t` models `dr0` through `dr7`.

## Control Flow

There is no runtime control flow. The header supplies ABI-shaped types and constants that other x86_64 debugserver code uses to size buffers, compute Mach state counts, pack/unpack remote register contexts, and manipulate debug registers.

## Dependencies

The only direct include is `<cinttypes>` for fixed-width integer types. Consumers depend on these definitions matching the platform Mach ABI expected by the kernel and by the x86_64 architecture implementation.

## Integration Points

`DNBArchImplX86_64.h` aliases these structs as `GPR`, `FPU`, `AVX`, `AVX512F`, `EXC`, and `DBG`. `DNBArchImplX86_64.cpp` uses their field names for register metadata offsets, register value copies, Mach state calls, breakpoint/watchpoint debug-register operations, and register context serialization.

## Risks

- The structures represent an ABI contract. Field order, padding, bitfield layout, and sizes must remain compatible with the Mach state flavors.
- The base FPU, AVX, and AVX512F structs intentionally repeat common prefixes; consumers must select offsets against the correct active state layout.
- Bitfields in the FP control/status structs can be compiler-layout sensitive, though they are used as part of a platform-specific implementation.
- The header defines names with leading double underscores, matching Mach naming style but occupying implementation-reserved namespace in standard C++ terms.

## Test and Build Signals

Compile-time signals include successful use of `sizeof` and `offsetof` in the x86_64 implementation. Runtime signals come from successful `thread_get_state`/`thread_set_state` calls for each flavor and correct register packet sizes. ABI regressions would likely appear as Mach errors, incorrect register values, or assertion failures in register context packing.
