# Research: sources/llvm-project/libc/fuzzing/__support/CMakeLists.txt

## Purpose
Registers fuzzers for LLVM libc support data structures and utilities.

## Important APIs/data structures
Uses `add_libc_fuzzer` to define `uint_fuzz`, `hashtable_fuzz`, SIMD-enabled `hashtable_opt_fuzz`, `weak_avl_fuzz`, and conditionally `freelist_heap_fuzz`.

## Control flow
CMake unconditionally adds integer, hashtable, optimized hashtable, and weak AVL fuzzers. `freelist_heap_fuzz` is added only for full builds that are not GPU targets, then its MSVC debug information format is cleared as a Windows workaround.

## Dependencies
Depends on support targets for big integers, hashtable, weak AVL, optional, and freelist heap. The optimized hashtable target compiles with `-D__LIBC_EXPLICIT_SIMD_OPT`.

## Integration points
Feeds the top-level fuzzing build and maps each support source file to a libFuzzer executable.

## Risks
The freelist heap fuzzer conflicts with GPU `_end` symbols and is deliberately excluded there. Windows debug info handling has an explicit workaround.

## Test/build signals
Building each registered fuzzer under eligible configurations validates target definitions and dependencies.
