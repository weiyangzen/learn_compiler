# Research: sources/llvm-project/bolt/lib/Core/BinaryData.cpp

## Purpose

`BinaryData.cpp` implements BOLT's `BinaryData` object model for symbols and data ranges in a binary file. It tracks aliases, addresses, sizes, alignment, parent relationships, section ownership, output placement, flags, movability, and formatted diagnostics.

## Important APIs and Data Structures

- `isAbsolute()` tests `SymbolRef::SF_Absolute`.
- `isMoveable()` allows movement only for non-absolute data with `IsMoveable` set and no parent, except top-level jump tables.
- `merge()` combines aliases and flags for data objects at the same address/section/output placement.
- `hasName()` and `nameStartsWith()` scan symbol aliases.
- `getSectionName()`, `getOutputSectionName()`, `getOutputAddress()`, `getOffset()`, `setSection()`, and `isMoved()` expose placement state.
- `print()` and `printBrief()` emit object/jump-table diagnostics.
- The constructor initializes section, address, size, alignment, flags, output section/offset, and primary symbol.

## Control Flow

`BinaryContext` creates and mutates `BinaryData` while reading symbols and fixing object holes. Aliases can be merged or appended. Output placement starts equal to input placement and changes when sections/data are moved. Diagnostic printing optionally includes aliases based on `print-aliases` or verbosity.

## Dependencies

The file depends on `BinaryData`, `BinarySection`, LLVM command-line options, regex support, `SymbolRef` flags, and BOLT verbosity options.

## Integration Points

`BinaryContext` uses `BinaryData` for global symbol registration, data relocation ownership, section mapping, jump-table data, GOT lookup, hole generation, and output address calculation. Relocation and metadata code use its parent/atomic-root relationships to reason about movable data.

## Risks

`merge()` asserts matching address, section, output offset, and compatible sizes; bad symbol discovery can trip these invariants. `getOutputAddress()` requires an assigned output section address. Parent relationships affect movability, so incorrect nesting can cause unsafe data movement or missed optimization. Alias printing depends on global option state.

## Test and Build Signals

Build signals include successful compilation with BOLT core headers. Behavioral signals include correct alias merging, stable output offsets, accurate moved/not-moved detection, valid parent-aware movability, readable diagnostics, and relocation ownership through `BinaryContext::validateHoles()`.
