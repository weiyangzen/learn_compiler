# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/namelist.h

## Purpose

`namelist.h` defines the runtime metadata object used by lowered NAMELIST I/O. It packages the group name, ordered items, descriptors, and any scope-specific non-type-bound defined I/O table needed while reading or writing a NAMELIST group.

## Important APIs/Data Structures

`Fortran::runtime::io::NamelistGroup` is the main data structure. Its nested `Item` pairs a lower-case NUL-terminated variable name with a `Descriptor`. `IsNamelistNameOrSlash(IoStatementState &)` is the lookahead helper used during NAMELIST input parsing.

## Control Flow

Lowering builds a static or dynamic `NamelistGroup`; runtime I/O walks `item[0..items)` in declaration order and uses each descriptor to access storage. During input, `IsNamelistNameOrSlash()` peeks for `/` or a name followed by assignment/substring/component syntax to disambiguate values from group item names.

## Dependencies

The header depends on `non-tbp-dio.h`, API attributes, `Descriptor`, and `IoStatementState`. It intentionally contains only declarations so NAMELIST I/O implementations can share the ABI layout.

## Integration Points

NAMELIST read/write entry points consume this structure, and the optional `NonTbpDefinedIoTable` connects derived-type NAMELIST components to visible defined formatted I/O interfaces.

## Risks

Names are expected to be lower-case and NUL-terminated; incorrect lowering would break lookup. Multiple scopes can require distinct `NamelistGroup` instances for the same Fortran group because defined I/O visibility may differ. The lookahead helper must not consume input incorrectly.

## Test/Build Signals

Build signals are successful inclusion by NAMELIST runtime sources. Test signals include NAMELIST groups preserving declaration order, scoped defined-I/O selection, slash termination, short-array handling, and boolean-like names such as `F` or `T` being parsed correctly.
