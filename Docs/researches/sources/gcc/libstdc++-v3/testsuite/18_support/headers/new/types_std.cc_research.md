# Research: sources/gcc/libstdc++-v3/testsuite/18_support/headers/new/types_std.cc

## Purpose
Checks that `<new>` exports the required types into namespace `std`.

## Important APIs/Data Structures
- Key standard/library entities exercised: `std::bad_alloc`, `std::nothrow_t`.

## Control Flow
- There is no runtime path; the DejaGNU `compile` action is itself the test.

## Dependencies
- Direct includes: `new`.
- The library surface under test is `<new>`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `<new>`.

## Risks
- Header-surface tests are vulnerable to namespace pollution, macro leakage, signature drift, and accidental dependency on nonstandard transitive includes.

## Test/Build Signals
- Primary harness action: `compile`.
- Relevant DejaGNU directives: `dg-do compile`.
