# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_fake_stack_test.cpp

## Purpose
This GTest file validates ASan's internal fake-stack implementation used for stack-use-after-return detection. It tests layout math, allocation behavior, frame lookup, and recursive stress behavior.

## Important APIs/Data Structures
The file uses `FakeStack`, `FakeFrame`, `FakeStack::Create()`, `FakeStack::Destroy()`, `AddrIsInFakeStack()`, `Allocate()`, and internal constants such as `kNumberOfSizeClasses` and shadow/flag offsets. `RecursiveFunction()` provides stress coverage.

## Control Flow
Early tests verify flag sizing, required size, and offsets. Creation/destruction tests allocate fake stacks with different scale parameters. Allocation tests request frames across size classes and verify returned addresses and metadata. The recursive stress test stores allocated frames in a map and checks uniqueness/reuse behavior under nesting.

## Dependencies
It includes `asan_fake_stack.h`, `asan_test_utils.h`, and `sanitizer_common/sanitizer_common.h`, so it directly reaches ASan runtime internals rather than only public sanitizer interfaces.

## Integration Points
It is listed in `ASAN_NOINST_TEST_SOURCES`, so it is linked against a freshly built ASan runtime without compiling the test itself with ASan instrumentation.

## Risks
The tests encode internal layout expectations, so legitimate fake-stack representation changes require updating tests. Scale- and alignment-sensitive assertions may be architecture-dependent.

## Test/Build Signals
Passing the `FakeStack.*` GTest cases in the no-instrumentation ASan unit-test binary is the primary signal.
