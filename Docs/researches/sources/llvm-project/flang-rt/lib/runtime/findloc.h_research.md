# Research: sources/llvm-project/flang-rt/lib/runtime/findloc.h

## Purpose
Provides the shared template implementation for the Fortran `FINDLOC` intrinsic across categories, kinds, masks, dimensions, and result integer kinds.

## Important APIs/Data Structures
Defines equality policies `Equality`, complex specializations, `CharacterEquality`, and `LogicalEquivalence`. Accumulators include `NumericFindlocAccumulator` and generic `LocationAccumulator`. Dispatch helpers include `TotalNumericFindlocSource`, `CharacterFindlocHelper`, `PartialNumericFindlocSource`, and `PartialCharacterFindlocHelper`.

## Control Flow
Accumulators compare each unmasked source element with the scalar target. On a match they record descriptor subscripts and either continue or stop based on `BACK`. `GetResult` converts stored subscripts to one-based coordinates or zeros. Total helpers use `DoTotalReduction`; dimensional helpers use partial reduction templates.

## Dependencies
Depends on `reduction-templates.h`, character comparison, public reduction declarations, descriptor type mapping, and `<complex>`.

## Integration Points
Included by `findloc-total.cpp` and `findloc-dim.cpp`. Its templates bridge public ABI symbols to the generic runtime descriptor reduction engine.

## Risks
Equality behavior across numeric kinds and complex/noncomplex combinations must match Fortran. Character comparison uses element byte sizes, so kind/length mistakes can cause false matches. `BACK` behavior depends on traversal/early-stop contracts.

## Test/Build Signals
Tests should exercise total and dimensional `FINDLOC`, all categories, mixed numeric kinds, complex equality edge cases, character lengths/kinds, logicals, masks, and no-match zeros.
