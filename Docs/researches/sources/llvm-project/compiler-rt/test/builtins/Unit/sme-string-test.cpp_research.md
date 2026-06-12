# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/sme-string-test.cpp

## Purpose

`sme-string-test.cpp` is an AArch64 compiler-rt builtins unit test for SME streaming-compatible string and memory entry points. It verifies that the `__arm_sc_*` implementations of `memcpy`, `memset`, `memmove`, and `memchr` return non-null or matching pointers and produce the same byte-level effects expected from standard C memory operations.

## Important APIs and Data Structures

- `extern "C"` declarations expose `__arm_sc_memcpy`, `__arm_sc_memset`, `__arm_sc_memmove`, and `__arm_sc_memchr` with C linkage so the C++ test can link against compiler-rt runtime symbols.
- `template <unsigned N> class Memory` is a fixed-size byte buffer wrapper used by all test blocks.
- `Memory::ptr[N]` stores the test bytes and `Memory::size` records the compile-time buffer size as a runtime value for comparisons.
- `Memory(unsigned stride = 0)` initializes the buffer to `i * stride` when a nonzero stride is supplied; otherwise it leaves the array without explicit initialization for cases that immediately overwrite all relevant bytes.
- `assert_equal(const Memory &other)` compares two buffers with `memcmp()`.
- `assert_equal(std::initializer_list<uint8_t>)` checks an exact byte sequence.
- `assert_elemt_equal_at(unsigned I, uint8_t elem)` checks a single byte at a selected offset.

## Control Flow

`main()` executes independent scoped test blocks. The first copies all eight bytes from a patterned source to a destination and checks both object equality and the literal sequence `{0,1,2,3,4,5,6,7}`. The second copies six bytes with source and destination offsets, ensuring bytes outside the target range remain unchanged.

The `memchr` block creates an eight-byte source with stride `4`, finds each byte with standard `memchr()`, validates the returned offset, and then compares every `__arm_sc_memchr()` result with the standard `memchr()` result for the same value and length.

The `memset` blocks set either a whole buffer or an offset subrange to byte value `2` and check exact byte sequences. The `memmove` blocks first cover a non-overlap move into an offset destination, then cover overlapping moves in both directions within the same buffer: `dst > src` followed by `dst < src`. Each runtime call is checked for a non-null return pointer before byte assertions run.

## Dependencies

The lit header requires `aarch64-target-arch` and `aarch64-sme-available`, and the run line builds with `%clangxx_builtins`, links `%librt`, and executes through `%run`. The source includes `<cassert>`, `<initializer_list>`, `<stdint.h>`, `<stdlib.h>`, and `<string.h>`. Standard `memcmp()` and `memchr()` provide comparison baselines, while `abort()` reports unexpected null returns from the runtime entry points.

## Integration Points

This file integrates with the compiler-rt builtins unit test suite for AArch64 SME support. The runtime symbols named by the `extern "C"` block must be provided by the linked builtins library. The test checks observable byte semantics and pointer-result equivalence against libc-style behavior, making it a focused integration point between compiler-rt's SME-aware implementations and the normal C memory-operation contract.

## Risks

The default `Memory` constructor leaves bytes uninitialized when `stride == 0`; current tests only compare such buffers after full initialization by a runtime operation, but future partial writes could expose indeterminate values. The assertions are compiled-time dependent: if `NDEBUG` were defined, `assert()` checks would disappear, leaving only the explicit null-return `abort()` checks. The test uses only eight-byte buffers, so it mainly covers small-size semantics and overlap direction rather than large-copy paths, alignment-sensitive paths, or long streaming-mode loops.

## Test and Build Signals

A passing lit run compiles the C++ file with `%clangxx_builtins`, links the builtins runtime, runs on an AArch64 SME-capable environment, and exits `0` with no output. Failure signals are assertion failures for byte or pointer mismatches, or `abort()` if any copy/set/move operation unexpectedly returns a null pointer. The `REQUIRES` line is also a build/run signal because the test should be skipped rather than run on targets without AArch64 SME availability.
