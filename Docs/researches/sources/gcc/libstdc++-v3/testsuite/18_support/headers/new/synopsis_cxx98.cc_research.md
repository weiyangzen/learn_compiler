# Research: sources/gcc/libstdc++-v3/testsuite/18_support/headers/new/synopsis_cxx98.cc

## Purpose
Restates declarations for `<new>` to catch signature or availability drift against the standard synopsis.

## Important APIs/Data Structures
- Key standard/library entities exercised: `std::bad_alloc`, `std::nothrow_t`.
- Local types used to shape the test: `nothrow_t`, `bad_alloc`.

## Control Flow
- There is no runtime path; the DejaGNU `compile (target c++98_only` action is itself the test.

## Dependencies
- Direct includes: `new`.
- Harness/build constraints: `dg-options "-std=gnu++98"`.
- The library surface under test is `<new>`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `<new>`.

## Risks
- Header-surface tests are vulnerable to namespace pollution, macro leakage, signature drift, and accidental dependency on nonstandard transitive includes.

## Test/Build Signals
- Primary harness action: `compile (target c++98_only`.
- Relevant DejaGNU directives: `dg-options "-std=gnu++98"`, `dg-do compile { target c++98_only`.
