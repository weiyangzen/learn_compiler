# Research: sources/llvm-project/flang-rt/lib/runtime/extrema-value.cpp

## Purpose
Defines ABI entry points for `MAXVAL`, `MINVAL`, and `NORM2`, including character-specific value reductions and dimensional numeric reductions.

## Important APIs/Data Structures
Exports character value entry points such as `MaxvalCharacter` and `MinvalCharacter`, dimensional entry points `MaxvalDim` and `MinvalDim`, and `Norm2Dim`. The implementation relies on `NumericExtremumAccumulator`, `CharacterExtremumAccumulator`, `MaxOrMinHelper`, and partial reduction helpers from `extrema.h`.

## Control Flow
Character value wrappers allocate or populate character result descriptors and dispatch by character kind. Numeric dimensional wrappers identify source category/kind and perform partial reductions along `DIM`. `NORM2` uses common partial reduction infrastructure with a norm accumulator rather than extrema comparison.

## Dependencies
Includes only `extrema.h`, which brings in descriptor reduction templates, character comparison, floating-point kind dispatch, and result allocation helpers.

## Integration Points
Called by frontend lowering for `MAXVAL`, `MINVAL`, and `NORM2` when runtime support is needed. Shares implementation infrastructure with `MAXLOC`, `MINLOC`, and `FINDLOC` style reductions.

## Risks
Result descriptor allocation and element length for character results are sensitive. Numeric extrema must handle identity values, masks, scalar masks, and empty reductions correctly. `NORM2` has numerical stability/overflow concerns.

## Test/Build Signals
Tests should include dimensional and total value reductions, character kinds/lengths, all-masked cases, empty extents, NaN values, and `NORM2` across real kinds.
