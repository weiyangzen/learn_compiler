# Research: sources/llvm-project/compiler-rt/lib/msan/msan.h

## Purpose
Provides MSan private declarations and target-specific virtual memory layouts for application, shadow, origin, allocator, and invalid regions. It also declares core runtime APIs used across MSan implementation files.

## Important APIs/Data Structures
Defines `MappingDesc` and per-platform `kMemoryLayout`, plus address translation macros `MEM_TO_SHADOW`, `SHADOW_TO_ORIGIN`, and `MEM_TO_ORIGIN`. `MEM_IS_APP`, `MEM_IS_SHADOW`, and `MEM_IS_ORIGIN` classify addresses through `addr_is_type`. Declares runtime flags/state, allocator APIs, reporting APIs, TSD APIs, initialization helpers, stack-trace macros, and `ScopedThreadLocalStateBackup`.

## Control Flow
Most control flow is compile-time platform selection. At runtime, `addr_is_type` scans the constant layout table and is expected to be optimized by unrolling. Stack-trace macros conditionally unwind based on origin tracking and initialization state.

## Dependencies
Includes sanitizer flags/internal definitions/stacktrace, MSan interface and flags, and UBSan platform support. It is included by nearly every MSan runtime implementation file.

## Integration Points
The compiler and runtime both rely on the shadow/origin mapping contract. Allocator region constants in `msan_allocator.cpp` must match `MappingDesc::ALLOCATOR` entries here. Platform initialization validates and maps these regions. Interceptors, poisoning, reporting, and interface functions use the address translation macros.

## Risks
Incorrect memory layout constants can make MSan fail at startup or corrupt unrelated mappings. TLS sizes `kMsanParamTlsSize` and `kMsanRetvalTlsSize` must remain synchronized with compiler instrumentation. Platform-specific macros are performance-critical and correctness-critical.

## Test/Build Signals
Compile-time signal is platform selection; unsupported targets hit `#error`. Runtime layout sanity is checked by `msan_linux.cpp` during shadow initialization. MSan tests indirectly validate mappings and exported APIs.
