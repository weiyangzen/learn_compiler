# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/CharacterConversion.cpp

## Purpose
`CharacterConversion.cpp` lowers `fir.char_convert` operations into explicit element-wise copy/convert loops when no runtime conversion helper is requested. The conversion is intentionally simple: it changes character storage width by truncation or zero extension, not by semantic character-set translation.

## Important APIs/Data Structures
- `CharacterConversion` is the generated pass from `CharacterConversionBase`.
- `CharacterConvertConversion` rewrites `fir::CharConvertOp`.
- `CharacterConversionOptions` currently only carries a future `runtimeName` hook.
- The rewrite consults `fir::KindMapping` to determine character kind bit widths.

## Control Flow
For each `fir.char_convert`, the pattern casts the count to index type, creates a `fir.do_loop` from zero to `count - 1`, and inside the loop converts the source and destination character pointers to integer sequence references of the corresponding bit width. It computes source and destination element addresses with `fir.coordinate_of`, loads the source element, truncates or zero-extends/converts to the destination integer type, and replaces the original conversion op with a `fir.store` inside the loop.

## Dependencies
The pass depends on FIR character, sequence, reference, convert, coordinate, load, store, and do-loop operations; MLIR arithmetic constants, subtraction, and unsigned extension; affine, func, arith, and FIR dialect legality; and `fir::getKindMapping` from the containing module.

## Integration Points
The pass runs on functions and removes `fir.char_convert` before later lowering stages that expect primitive FIR/arith operations. It exposes no runtime path yet: setting the pass option that requests runtime calls causes pass failure.

## Risks
The conversion is byte/word-width based and does not implement real encoding conversion. It assumes the source and destination values have pointer element types that unwrap to `fir::CharacterType`. The upper-bound calculation `count - 1` can be sensitive to zero counts depending on `fir.do_loop` semantics. The runtime-call option is a stub and deliberately fails.

## Test/Build Signals
Tests should verify `fir.char_convert` becomes a `fir.do_loop` with integer element load/store for narrowing and widening character kinds. Option coverage should confirm the runtime-name path fails until implemented. Build signals include dialect conversion success with `fir.char_convert` marked illegal.
