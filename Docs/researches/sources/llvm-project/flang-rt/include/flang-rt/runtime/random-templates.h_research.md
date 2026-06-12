# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/random-templates.h

## Purpose

`random-templates.h` provides common template code for filling `RANDOM_NUMBER` harvest descriptors with real or unsigned values from Flang runtime's deterministic linear-congruential generator.

## Important APIs/Data Structures

`random::Generator`, `GeneratedWord`, `range`, `rangeBits`, global `lock`, `generator`, `nextValue`, `GetNextValue()`, `GenerateReal<REAL, PREC>()`, and `GenerateUnsigned<UINT>()` are the important contracts.

## Control Flow

Callers enter a `CriticalSection`, traverse descriptor elements by lower-bound subscripts, consume one or more generator words per element, combine enough bits for the requested precision or integer width, and store the result through typed descriptor access.

## Dependencies

The header depends on `descriptor.h`, `lock.h`, `numeric-templates.h`, common optional support, `<random>`, and descriptor subscript utilities.

## Integration Points

Normal random runtime entries and the REAL(16) quadmath `RandomNumber16` entry instantiate these templates. The shared lock serializes global generator state across callers.

## Risks

All generation uses a global locked generator, so behavior is deterministic but serialized. Bit assembly must avoid bias for real results and preserve the `[0,1)` range. Descriptor rank, element type, and lower bounds must be valid before entry.

## Test/Build Signals

Build signals are successful instantiation for supported harvest types. Tests should check reproducibility after seeding, correct descriptor traversal, REAL(16) precision, unsigned width coverage, and no out-of-range real values.
