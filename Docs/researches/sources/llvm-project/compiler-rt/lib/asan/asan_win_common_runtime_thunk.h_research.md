# Research: sources/llvm-project/compiler-rt/lib/asan/asan_win_common_runtime_thunk.h

## Purpose
`asan_win_common_runtime_thunk.h` declares Windows CRT section names and static-thunk initialization used by ASan runtime thunk object files.

## Important APIs/Data Structures
- Section pragmas define `.CRT$XIB`, `.CRT$XID`, `.CRT$XCAB`, `.CRT$XTW`, `.CRT$XTY`, and `.CRT$XLAB`.
- Under `SANITIZER_STATIC_RUNTIME_THUNK`, it declares `extern "C" void __asan_initialize_static_thunk();`.

## Control Flow
The header itself has no executable flow. Thunk source files include it so their initializer and terminator function pointers land in the intended CRT ordering buckets.

## Dependencies
The declarations are enabled only for static or dynamic runtime thunk builds and depend on sanitizer Windows definitions.

## Integration Points
- Included by common, dynamic, and static Windows runtime thunk implementations.
- The section ordering coordinates cloned variable initialization, SEH filter setup, global unregistration scheduling, and TLS initialization.

## Risks
- Incorrect section names or ordering can make ASan initialize after instrumented constructors or miss global destructor unregistration.
- The header is Windows/MSVC-specific; using it outside thunk configurations should be avoided.

## Test/Build Signals
- Build artifacts should contain the expected `.CRT$*` contributions.
- Constructor/destructor ordering tests on Windows ASan DLL builds are the main behavioral signal.
