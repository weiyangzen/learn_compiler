# Research: sources/llvm-project/flang/include/flang/Evaluate/initial-image.h

## Purpose
This header represents byte images of initialized storage during DATA statement processing and conversion back into constant initializer expressions or pointer initializers.

## Important APIs/data structures
`InitialImage` stores `data_` bytes and a map of pointer initializers keyed by offset. The `Result` enum distinguishes success, unchanged writes, non-constant data, range errors, size/length mismatches, and too many elements.

`Add` overloads accept constants or expressions and copy their bytes into the image. Character constants receive special element-length handling and blank padding. Derived constants are declared as a separate overload. `AddPointer` records pointer initialization. `Incorporate` copies ranges between images. `AsConstant` and `AsConstantPointer` reconstruct expressions from the byte image.

## Control flow
Generic `Add` returns `NotAConstant`. Constant `Add` checks offset bounds, computes element byte size through `MeasureSizeInBytes`, verifies byte count, compares existing data for no-change detection, and then copies. Character `Add` iterates shaped elements in array order, pads short scalars, detects length mismatches, and writes each element.

## Dependencies
The header includes `expression.h` and uses constants, dynamic types, shapes, folding context, and `ToInt64`.

## Integration points
Designator folding maps DATA objects to byte offsets; `InitialImage` then applies values to those offsets. Later conversion to `Expr<SomeType>` feeds symbol initialization.

## Risks
The non-character byte-copy path contains a TODO for endianness, so target byte order can be a correctness issue. Bounds and size computations mix signed offsets with `std::size_t`; overflow-sensitive tests matter. Character element byte length must align with kind and shape.

## Test/build signals
Tests should cover overlapping writes, no-change detection, range errors, character padding, length mismatch, zero-byte writes, pointer initializer round-trips, and reconstruction with `padWithZero`.
