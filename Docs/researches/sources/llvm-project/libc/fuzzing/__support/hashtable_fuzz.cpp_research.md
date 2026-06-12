# Research: sources/llvm-project/libc/fuzzing/__support/hashtable_fuzz.cpp

## Purpose
Differentially fuzzes LLVM libc hashtable behavior across two table instances with different initial capacities and seeds.

## Important APIs/data structures
Uses `ENTRY`, `internal::HashTable`, `cpp::string_view`, a custom fuzzer mutator, `Action`, `global_status`, and a RAII `HashTable` wrapper.

## Control flow
The custom mutator preserves the payload grammar: two capacity/seed headers followed by find, insert, or cross-check actions. The fuzzer constructs two tables, applies each action, and traps if find results, inserted data pointers, or iterator cross-checks differ.

## Dependencies
Depends on libFuzzer's `LLVMFuzzerMutate`, LLVM libc hash table internals, `ENTRY`, bit casting, and string views.

## Integration points
Built as both normal and SIMD-optimized hashtable fuzzers by the support fuzzing CMake file.

## Risks
The harness stores keys as pointers into the fuzz input buffer, so table behavior assumes that buffer remains stable for the run. Cross-check logic dereferences matching finds and relies on both tables containing equivalent key sets.

## Test/build signals
Running `hashtable_fuzz` or `hashtable_opt_fuzz` should trap on behavioral divergence between seeded table instances.
