# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/modifiers/assign/wchar_t/move_assign_optim.cc

## Purpose
Code-generation regression checking that move assignment optimizes to a path that does not reference throwing allocation/length-error helpers.

## Important APIs/Data Structures
- `basic_string::assign` modifier coverage for wide-character strings
- Explicit exception-path assertions for bounds or allocation-sensitive modifier calls

## Control Flow
- The file defines a tiny wrapper around move assignment and relies on final assembler scans to prove the inlined code path does not reference throwing helpers.

## Dependencies
- DejaGnu directives embedded in comments control language mode, target requirements, or expected diagnostics/assembly scans

## Integration Points
- Touches the core `basic_string` storage/update machinery, so regressions often indicate aliasing, reallocation, iterator, or overload-resolution bugs in the implementation.

## Risks
- Most modifier regressions here involve self-aliasing, iterator invalidation, bounds checking, or incorrect overload ranking between pointer and `string_view` candidates.
- Move-assignment tests rely on allocator propagation/equality semantics; changes in those rules can alter whether storage stealing is legal.

## Test/Build Signals
- DejaGnu mode/target signals: dg-options "-O1 -g0"; dg-do compile { target c++11; dg-final { scan-assembler-not "__throw_length_error"; dg-final { scan-assembler-not "__throw_bad_alloc"
- Assembler scan directives are part of the acceptance criteria
- Successful compilation is the primary signal; there is no runtime verification body
