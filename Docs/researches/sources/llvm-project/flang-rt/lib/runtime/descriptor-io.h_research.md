# Research: sources/llvm-project/flang-rt/lib/runtime/descriptor-io.h

## Purpose
Declares descriptor-based I/O entry points for input and output directions.

## Important APIs/data structures
Declares template `DescriptorIO<Direction DIR>(IoStatementState &, const Descriptor &, const NonTbpDefinedIoTable * = nullptr)` and extern template instantiations for `Direction::Output` and `Direction::Input`. Forward declarations cover `Descriptor`, `IoStatementState`, and `NonTbpDefinedIoTable`.

## Control flow
The header has no executable flow. It defines the public template boundary that `descriptor-io.cpp` implements and explicitly instantiates.

## Dependencies
Includes `flang-rt/runtime/connection.h` for `Direction` and I/O connection definitions. It keeps dependencies light through forward declarations.

## Integration points
Included by runtime I/O statement code that transfers arbitrary descriptor values. The optional defined I/O table parameter allows callers to override or thread non-type-bound defined I/O lookup through nested operations.

## Risks
Template declarations and extern instantiations must stay synchronized with the implementation. Direction mismatches are detected at runtime in the implementation, not by this header alone.

## Test/build signals
Build signal is successful linking against the explicit input/output instantiations. Behavioral coverage belongs to `descriptor-io.cpp` tests. No local build or test was run for this research note.
