# Research: sources/llvm-project/flang-rt/lib/runtime/descriptor-io.cpp

## Purpose
Implements descriptor-driven data-list item I/O for formatted and unformatted input/output, covering intrinsic types, character/logical/complex handling, derived-type component traversal, and defined I/O procedures.

## Important APIs/data structures
Exports template `DescriptorIO<Direction::Output/Input>`. Internal tickets include `DescriptorIoTicket<DIR>` and `DerivedIoTicket<DIR>`. Helpers include `FormattedIntegerIO`, `FormattedRealIO`, `FormattedComplexIO`, `FormattedCharacterIO`, `FormattedLogicalIO`, `DefinedFormattedIo`, and `DefinedUnformattedIo`. Uses `IoStatementState`, `DataEdit`, `NonTbpDefinedIoTable`, `Descriptor`, and `typeInfo::SpecialBinding`.

## Control flow
`DescriptorIO` installs the appropriate non-type-bound defined I/O table and starts a work queue. `DescriptorIoTicket::Begin` verifies direction, begins records for input, then branches into unformatted or formatted handling. Intrinsic formatted I/O loops over elements and dispatches edit-input/output helpers by category and kind. Derived formatted I/O defers to `Continue`, which tries defined I/O for each element and otherwise recurses through components. Unformatted I/O transfers contiguous blocks when possible or elementwise when byte swapping/noncontiguity requires it.

## Dependencies
Includes edit input/output, unit, descriptor, I/O statement, namelist, terminator, type-info, work-queue, optional/restorer, uint128, cpp-type, and freestanding tools.

## Integration points
All descriptor-based I/O data-list transfers pass through this layer. It integrates with child I/O for defined I/O, external/internal units, namelist/list-directed formatting, unformatted byte swapping, and `INQUIRE(IOLENGTH=)`.

## Risks
Defined I/O child-unit handling must restore parent state and propagate `IOSTAT/IOMSG`. List-directed null values and namelist early exits are nuanced. Complex formatted input consumes two real fields. Endianness swapping differs for character and complex element subcomponents.

## Test/build signals
Tests should cover all intrinsic kinds, list-directed input/output, namelist nulls, derived defined formatted/unformatted I/O, internal defined I/O, byte-swapped unformatted I/O, noncontiguous arrays, and `IOLENGTH`. No local build or test was run for this research note.
