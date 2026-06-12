# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_atomic.h

## Purpose
Defines the sanitizer runtime's platform-neutral atomic interface and dispatches to compiler-specific implementations. It gives the rest of libsanitizer a small set of atomic types and operations without depending directly on C++ standard atomics.

## Important APIs/Data Structures
- `enum memory_order`: mirrors standard-style atomic memory orders, using compiler builtin numeric values when available.
- Atomic wrapper structs:
  `atomic_uint8_t`
  `atomic_uint16_t`
  `atomic_sint32_t`
  `atomic_uint32_t`
  `atomic_uint64_t`
  `atomic_uintptr_t`
- Compiler dispatch:
  includes `sanitizer_atomic_clang.h` for Clang/GCC-family compilers and `sanitizer_atomic_msvc.h` for MSVC.
- Convenience helpers:
  `atomic_load_relaxed`
  `atomic_store_relaxed`

## Control Flow
At compile time, the header selects one backend based on compiler macros. At runtime, callers use the backend-defined functions `atomic_load`, `atomic_store`, `atomic_fetch_add`, `atomic_fetch_sub`, `atomic_exchange`, and compare-exchange helpers through the common wrapper types. The top-level header itself only contributes type definitions and relaxed shorthand wrappers.

## Dependencies
- `sanitizer_internal_defs.h` for sanitizer integer types and alignment attributes.
- Backend headers supply the actual implementations and additional helpers such as fences and `proc_yield`.

## Integration Points
Used throughout libsanitizer for low-level shared state such as verbosity flags, allocator counters, crash-state latches, and reporting locks. The custom wrapper types make it possible to keep ABI and codegen predictable across compilers and unusual runtime environments.

## Risks
- The API surface intentionally resembles standard atomics but is not identical; misuse of the custom `memory_order` enum or assumptions about missing operations can introduce subtle synchronization bugs.
- Backend choice is compiler-driven rather than platform-driven, so unusual toolchains must match one of the supported branches.
- `atomic_uint64_t` forces 8-byte alignment because some targets would otherwise misalign 64-bit atomics.

## Test/Build Signals
Build success on both GCC/Clang and MSVC paths is the basic signal. Concurrency-heavy runtime tests indirectly validate this layer by stressing allocator stats, crash-state acquisition, and other shared state built on top of these wrappers.
