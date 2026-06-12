# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_interface_internal.h

## Purpose
Defines the internal C ABI for MemProf runtime entry points used by compiler instrumentation and sanitizer_common integration.

## Important APIs/Data Structures
Important declarations include memory access callbacks such as load/store recording, range recording helpers like `__memprof_record_access` and `__memprof_record_access_range`, profile dump/reset functions, and accumulated stats printing interfaces.

## Control Flow
Control flow enters the runtime from instrumented code through these declarations: scalar loads/stores update shadow counters, range callbacks cover bulk operations, and explicit dump/reset calls control profile output.

## Dependencies
Depends on sanitizer interface attribute macros and common integer types. It intentionally uses C linkage for compiler-generated calls.

## Integration Points
Integrates compiler instrumentation, runtime initialization, allocator profile dumping, and external sanitizer interfaces. `memprof_rtl.cpp`, `memprof_allocator.cpp`, and stats code provide definitions for many symbols declared here.

## Risks
Risks include ABI breakage, missing `INTERFACE_ATTRIBUTE`, and instrumentation calling callbacks before the runtime has initialized shadow memory. Version checking in `memprof_init_version.h` helps manage incompatible changes.

## Test/Build Signals
Build signals are symbol resolution for instrumented programs. Tests should compile instrumented load/store/range code and call profile dump/reset interfaces.

## Additional Notes
Additional notes: The interface includes both scalar callbacks (`__memprof_load`, `__memprof_store`) and generic access-record callbacks used by range instrumentation, plus weak globals for default options, profile filename, and histogram mode. This allows compiler instrumentation and linked binaries to configure runtime behavior without including private C++ headers.
