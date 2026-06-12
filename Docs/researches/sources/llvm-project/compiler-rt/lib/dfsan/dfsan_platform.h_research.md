# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_platform.h

## Purpose
`dfsan_platform.h` defines DFSan's supported virtual memory layouts and address-translation macros. It maps application memory to one-byte-per-byte shadow memory and to origin memory on supported 64-bit Linux platforms.

## Important APIs/Data Structures
- `MappingDesc` describes memory regions with `start`, `end`, type, and diagnostic name.
- Region types are `INVALID`, `ALLOCATOR`, `APP`, `SHADOW`, and `ORIGIN`.
- `kMemoryLayout[]` has platform-specific layouts for AArch64, s390x, and other 64-bit Linux targets.
- `MEM_TO_SHADOW(mem)`, `SHADOW_TO_ORIGIN(shadow)`, and `MEM_TO_ORIGIN(mem)` implement address translation.
- `addr_is_type()`, `MEM_IS_APP`, `MEM_IS_SHADOW`, and `MEM_IS_ORIGIN` validate region membership.

## Control Flow
This header provides inline region checks. `dfsan.cpp` iterates `kMemoryLayout[]` during initialization to sanity-check mapping arithmetic, map shadow/origin regions, protect invalid regions, and check allocator compatibility. Runtime helpers use the macros for fast per-address shadow/origin lookup.

## Dependencies
- Includes sanitizer_common platform and common headers.
- Requires `SANITIZER_LINUX && SANITIZER_WORDSIZE == 64`; otherwise it emits a preprocessor error.
- Allocator entries must stay synchronized with constants in `dfsan_allocator.cpp`.

## Integration Points
- `dfsan.h` uses the mapping macros in `shadow_for()` and `origin_for()`.
- `dfsan.cpp` uses `kMemoryLayout` for startup mapping, `dfsan_flush()`, and layout sanity checks.
- `dfsan_allocator.cpp` relies on the allocator region being represented here for dry-run availability checks.

## Risks
- Mapping constants are architecture-specific and sensitive to ASLR, PIE placement, heap placement, and maximum user virtual address.
- If allocator ranges drift from `dfsan_allocator.cpp`, initialization may succeed incorrectly or fail on valid programs.
- `addr_is_type()` is performance-critical and relies on compiler unrolling over the constant layout array.
- Unsupported platforms fail at preprocessing time.

## Test/Build Signals
- Startup tests on x86_64, AArch64, and s390x validate layout compatibility.
- Fatal messages from `InitShadowWithReExec()` or `CheckMemoryLayoutSanity()` indicate mapping contract violations.
- Non-PIE and high-entropy ASLR tests exercise layout edge cases and re-exec behavior.
