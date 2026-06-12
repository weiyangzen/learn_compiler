# Research: sources/gcc/libstdc++-v3/testsuite/18_support/headers/new/synopsis.cc

## Purpose
Restates declarations for `<new>` to catch signature or availability drift against the standard synopsis.

## Important APIs/Data Structures
- Key standard/library entities exercised: `std::nothrow_t`, `std::align_val_t`.
- Local types used to shape the test: `nothrow_t`, `bad_alloc`, `bad_array_new_length`, `align_val_t`.

## Control Flow
- There is no runtime path; the DejaGNU `compile (target c++11` action is itself the test.

## Dependencies
- Direct includes: `new`.
- The library surface under test is `<new>`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `<new>`.

## Risks
- Header-surface tests are vulnerable to namespace pollution, macro leakage, signature drift, and accidental dependency on nonstandard transitive includes.

## Test/Build Signals
- Primary harness action: `compile (target c++11`.
- Relevant DejaGNU directives: `dg-do compile { target c++11`.
