# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_linux_test.cpp

## Purpose
This Linux-only test covers Linux-specific sanitizer helpers for thread listing, environment updates, thread descriptor sizing, and library-name matching.

## Important APIs/Data Structures
It defines `TidReporterArgument` and `ThreadListerTest`. Important APIs include `GetTid`, `ThreadLister::ListThreads`, `ThreadLister::LoadStatus`, `SetEnv`, `InitTlsSize`, `ThreadDescriptorSize`, and `LibraryNameIs`.

## Control Flow
The fixture spawns many pthreads that report their TIDs and wait for teardown. Tests compare `ThreadLister` output against known TIDs, ensure repeated listing does not lose threads, add a new thread after constructing the lister, verify environment setting, and on x86 non-Android compare computed thread descriptor size with pthread stack layout.

## Dependencies
The file is guarded by `SANITIZER_LINUX` and depends on pthreads, scheduler/stdlib headers, sanitizer Linux/file/common headers, and GoogleTest.

## Integration Points
Thread enumeration and TLS sizing are used by stop-the-world, leak detection, stack scanning, and sanitizer platform initialization.

## Risks
The tests rely on `/proc` thread visibility, pthread implementation details, and x86 glibc stack descriptor placement. Host restrictions can cause environmental failures.

## Test/Build Signals
Passing on Linux indicates thread lister state, status loading, environment mutation, and selected TLS/thread descriptor assumptions are valid for the runtime.
