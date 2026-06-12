# Research: sources/llvm-project/lldb/source/Plugins/MemoryHistory/asan/MemoryHistoryASan.cpp

## Purpose
This file implements LLDB's ASan memory-history provider, allowing users to ask where a memory address was allocated and freed when the debuggee has AddressSanitizer runtime support.

## Important APIs/data structures
Important APIs are `MemoryHistoryASan::CreateInstance`, `Initialize`, `Terminate`, and `GetHistoryThreads`. The helper `CreateHistoryThreadFromValueObject` converts expression result fields into `HistoryThread` instances. The embedded expression calls `__asan_get_alloc_stack` and `__asan_get_free_stack`.

## Control flow
Plugin creation scans target modules for `__asan_get_alloc_stack`. `GetHistoryThreads` selects an expression execution thread and frame, evaluates a C++ expression that fills allocation/free trace arrays, and then converts nonzero PCs into synthetic threads named for allocation or deallocation history.

## Dependencies
The implementation depends on LLDB plugin management, target/process/thread APIs, user expression evaluation, `ValueObject` expression paths, ASan instrumentation utility helpers, and `HistoryThread` from the process utility plugin.

## Integration points
The plugin registers under the name `asan` and is selected by the memory-history subsystem. It integrates with the target module list for detection, the expression engine for runtime calls, preferred ASan module selection, and the process extended thread list for retaining synthetic threads.

## Risks
Expression evaluation can fail because the process is stopped in an unsuitable state, the ASan runtime symbols are absent, or the preferred module/PC type is wrong. The code assumes ASan thread IDs are converted to LLDB TIDs by adding one. Trace entries of `0`, `1`, and invalid address are filtered, but malformed value-object layouts can still produce incomplete history.

## Test/build signals
Build success requires the CMake target's LLDB expression and process utility dependencies. Runtime tests should launch an ASan binary, allocate/free memory, invoke memory history on an address, and assert that synthetic history threads are produced with symbolizable PCs.
