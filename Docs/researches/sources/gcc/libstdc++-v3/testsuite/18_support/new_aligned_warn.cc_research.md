# Research: sources/gcc/libstdc++-v3/testsuite/18_support/new_aligned_warn.cc

## Purpose
PR c++/86878 has a patch to make these warn Exercises libstdc++ support facilities in a `compile (target c++17` libstdc++ testsuite case. Expected warnings are part of the observable contract, not incidental output.

## Important APIs/Data Structures
- Key standard/library entities exercised: `std::align_val_t`, `std::nothrow_t`.

## Control Flow
- `main()` contains the whole test body, so success means translation plus clean process exit.
- Diagnostic flow also matters because the test is preserving expected warning behavior.

## Dependencies
- Direct includes: `new`.
- Harness/build constraints: `dg-options "-Wattributes"`.
- The library surface under test is libstdc++ support facilities, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for libstdc++ support facilities.

## Risks
- Warning-preservation tests are sensitive to GCC warning-policy changes, attribute handling, deprecation status, and nodiscard wording.

## Test/Build Signals
- Primary harness action: `compile (target c++17`.
- Relevant DejaGNU directives: `dg-options "-Wattributes"`, `dg-do compile { target c++17`, `dg-warning "power of two" "" { xfail *-*-*`, `dg-warning "power of two" "" { xfail *-*-*`, `dg-warning "power of two" "" { xfail *-*-*`, `dg-warning "power of two" "" { xfail *-*-*`.
- Expected-warning cases rely on `dg-warning` or `dg-bogus` markers as part of the contract.
