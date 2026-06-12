# Research: sources/llvm-project/compiler-rt/lib/xray/tests/unit/CMakeLists.txt

## Purpose

`xray/tests/unit/CMakeLists.txt` lists and registers the XRay unit test executable sources.

## Important APIs and Data Structures

It sets `TEST_SOURCES` to allocator, buffer queue, FDR controller/writer, function call trie, profile collector, segmented array, helper, and main test files, then calls `add_xray_unittest(XRayTest SOURCES ${TEST_SOURCES})`.

## Control Flow

The parent test CMake file provides `add_xray_unittest`; this file supplies the source list for a single XRay unit test target.

## Dependencies

It depends on the parent test CMake environment, GoogleTest, and the runtime/helper sources included in the test list.

## Integration Points

It gathers the unit tests for core XRay data structures and logging helpers into the compiler-rt test suite.

## Risks

Omitting a test source silently drops coverage. Adding tests that require unavailable platform features may break cross-platform test builds.

## Test and Build Signals

Build signals are `XRayTest` compiling and linking. Runtime signals are all listed GoogleTest suites executing under lit or direct test invocation.
