# Research: sources/llvm-project/compiler-rt/lib/orc/simple_packed_serialization.h

## Purpose

`simple_packed_serialization.h` implements the ORC runtime's compact binary serialization framework for wrapper-function calls. It defines byte buffers, SPS type tags, serialization traits for primitives and containers, tuple/optional/string/map support, and encodings for `Error`/`Expected` results.

## Important APIs and Data Structures

Important APIs include `SPSOutputBuffer`, `SPSInputBuffer`, `SPSSerializationTraits`, `SPSArgList`, `SPSEmpty`, `SPSExecutorAddr`, `SPSTuple`, `SPSOptional`, `SPSSequence`, `SPSString`, `SPSMap`, `SPSError`, `SPSExpected`, `detail::SPSSerializableError`, and `detail::SPSSerializableExpected`.

## Control Flow

Callers compute serialized size, allocate an output buffer, and serialize arguments recursively through `SPSArgList` and `SPSSerializationTraits`. Deserialization consumes bytes from `SPSInputBuffer`, rejecting truncated inputs. Primitive integer values are byte-normalized through endianness helpers. Sequence-like types encode a count followed by elements; tuples serialize fields in order; optionals encode presence then value; errors/expected values encode success/failure plus string payloads where needed.

## Dependencies

The header depends on `adt.h` for spans, `endianness.h`, `error.h`, `stl_extras.h`, and standard optional, string, string_view, tuple, type-trait, unordered-map, vector, and utility headers.

## Integration Points

All wrapper functions in the ORC runtime use SPS tags to define their wire ABI. Platform headers add custom traits for platform metadata, and wrapper-function utilities use these traits for controller/executor calls.

## Risks

The serialized layout is an ABI between controller and executor; field order, sizes, and endian handling must stay synchronized. `string_view` deserialization points into the input buffer, so lifetimes are limited. Deserialization failures return false without detailed diagnostics unless wrapped at a higher level. Error serialization loses typed error identity by converting to strings.

## Test and Build Signals

Build signals are successful template instantiation for primitives, sequences, maps, tuples, optionals, errors, expected values, and platform metadata. Test signals come from simple-packed-serialization unit tests and from successful wrapper calls across platform runtimes.
