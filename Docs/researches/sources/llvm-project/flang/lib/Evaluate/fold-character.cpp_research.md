# Research: sources/llvm-project/flang/lib/Evaluate/fold-character.cpp

## Purpose

`fold-character.cpp` folds character intrinsic functions and character operations into constants when their arguments are compile-time values.

## Important APIs and Data Structures

- `GetConstantLength()` folds an expression and extracts a constant character length.
- `Identity()` creates repeated identity strings for reductions using a known length.
- `FoldIntrinsicFunction<Character KIND>()` handles character-result intrinsics.
- `FoldOperation(Concat<KIND>)` folds concatenation and elementwise concatenation.
- `FoldOperation(SetLength<KIND>)` folds explicit character length adjustment.

## Control Flow

The intrinsic folder dispatches by specific intrinsic name. Elemental intrinsics such as `char`, `achar`, `adjustl`, and `adjustr` use generic elemental folding helpers. `max`, `min`, `maxval`, and `minval` route through reduction helpers with kind-specific identity values. `new_line`, `repeat`, `trim`, and compiler information builtins produce constants when arguments and limits permit. Concatenation and set-length operations first attempt elementwise array folding, then scalar constant folding.

## Dependencies

The file depends on `fold-implementation.h` and `fold-reduction.h`, which provide generic folding, elemental folding, reductions, scalar constant extraction, diagnostics, and `CharacterUtils` access.

## Integration Points

Character folding feeds initialization checking, specification expressions, constant propagation, and intrinsic evaluation. It uses `targetCharacteristics()` for compiler option and version builtins. `Expr<Character>::LEN()` in `expression.cpp` complements this file by preserving length information when a full value cannot be folded.

## Risks

`CHAR` and `ACHAR` range warnings depend on character kind and ASCII assumptions inherited from `CharacterUtils`. `REPEAT` has a compile-time sanity limit of one MiB; changes to this threshold affect portability diagnostics and resource use. `maxval` and `minval` require a known character length to create identity values, so unknown lengths prevent folding. `SetLength` must handle truncation and blank padding exactly.

## Test and Build Signals

Tests should cover all folded character intrinsics, out-of-range character codes, reductions over character arrays, `REPEAT` negative and too-large counts, compiler option/version builtins, concatenation, set length, scalar and array elementwise cases, and every supported character kind.
