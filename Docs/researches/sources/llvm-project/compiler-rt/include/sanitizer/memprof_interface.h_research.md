# Research: sources/llvm-project/compiler-rt/include/sanitizer/memprof_interface.h

## Purpose
This header exposes the public MemProfiler interface for LLVM compiler-rt. It gives instrumented code, manual integrations, debuggers, and tests stable entry points for recording memory accesses, reacting to MemProf errors, printing accumulated state, and controlling profile dump/reset behavior.

## Important APIs/Data Structures
The file defines a compact C ABI with no structs or classes:

- `__memprof_record_access_range(void const volatile *addr, size_t size)` records an access to an allocated byte range `[addr, addr + size)`.
- `__memprof_record_access(void const volatile *addr)` records an access to a single allocated address.
- `__memprof_on_error()` is an optional user-provided callback invoked immediately when MemProf detects an error.
- `__memprof_print_accumulated_stats()` prints runtime statistics to `stderr`.
- `__memprof_default_options()` is an optional user-provided default option hook, also configurable through the `-memprof-runtime-default-options` LLVM flag.
- `__memprof_profile_dump()` writes the accumulated memory profile to the current profile file and returns `0` on success.
- `__memprof_profile_reset()` closes the current profile file descriptor when appropriate and resets internal state so a later dump reopens the profile filename.

The runtime owns the relevant data structures: access accounting, accumulated statistics, option state, output-file state, and profile serialization buffers.

## Control Flow
The normal flow starts with compiler instrumentation or manual code calling the record-access APIs as allocated memory is used. MemProf aggregates those observations inside runtime state. If an error is detected, the runtime can call `__memprof_on_error()` before a later crash or shutdown prevents report emission.

Inspection and output are separate flows. A debugger or test can call `__memprof_print_accumulated_stats()` to view current statistics. Code can call `__memprof_profile_dump()` to write the current profile, then call `__memprof_profile_reset()` to close and clear the output state for another profiling round in the same process.

## Dependencies
The direct dependency is `<sanitizer/common_interface_defs.h>`, which supplies `SANITIZER_CDECL` and shared type declarations such as `size_t`. All behavior depends on the MemProf runtime linked into the process. The option callback also interacts with LLVM build/runtime configuration through the documented `-memprof-runtime-default-options` flag.

## Integration Points
The access-recording APIs are integration points for instrumentation and any custom code that must make memory accesses visible to MemProf. The comments require the referenced memory to have been allocated by the program, which ties these calls to allocator/runtime correctness.

The profile lifecycle APIs integrate with long-running processes, test harnesses, and debugger workflows that need explicit dump timing or multiple profiling windows. `__memprof_on_error()` integrates with crash diagnostics by giving the binary a chance to react at detection time. `__memprof_default_options()` integrates sanitizer configuration into the program image rather than relying only on external environment or driver flags.

## Risks
Calling the record-access APIs on unallocated, stale, or invalid addresses violates the documented contract and can corrupt profile meaning or trigger runtime failures. Incorrect `size` values for range recording can similarly skew the profile.

Profile reset and dump calls carry lifecycle risk. Resetting while another part of the program expects the current output descriptor to remain valid can split or lose profiling output. Error callbacks run in sensitive reporting paths, so complex callback logic can introduce reentrancy, allocation, or crash hazards.

Because the header is only an ABI declaration layer, consumers must not assume any specific profile file format or internal counter layout from this file alone.

## Test/Build Signals
The header should compile in C and C++ translation units and requires the shared sanitizer interface definitions. Link tests need a MemProf runtime that exports the declared symbols, except that optional user hooks may be supplied by the consuming binary.

Behavioral tests should check that access records are accepted for valid allocated memory, `__memprof_profile_dump()` returns `0` on a successful dump, `__memprof_profile_reset()` permits a later dump round, accumulated stats print without crashing, default options are observed, and `__memprof_on_error()` is invoked in a controlled error scenario.
