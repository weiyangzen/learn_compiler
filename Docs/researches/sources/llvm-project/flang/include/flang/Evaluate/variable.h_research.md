# Research: sources/llvm-project/flang/include/flang/Evaluate/variable.h

## Purpose
This header defines evaluation-layer data reference and designator structures for Fortran variables, components, arrays, coarrays, substrings, complex parts, descriptor inquiries, and type parameter inquiries. It represents constrained Fortran data access forms in strongly typed C++ variants.

## Important APIs/Data Structures
`BaseObject`, `Component`, `NamedEntity`, `TypeParamInquiry`, `Triplet`, `Subscript`, `ArrayRef`, `CoarrayRef`, `DataRef`, `Substring`, `ComplexPart`, `Designator<T>`, and `DescriptorInquiry` form the reference model. Common operations include `Rank()`, `Corank()`, `LEN()`, `GetFirstSymbol()`, `GetLastSymbol()`, `AsFortran()`, and equality.

## Control Flow
The structures encode nested access through variants and copyable indirections. A `DataRef` can be a symbol, component, array ref, or coarray ref; a `Designator<T>` extends this with substrings for character results and complex parts for real results. Coarray refs optionally carry `STAT=`, `TEAM=`/`TEAM_NUMBER=`, and `NOTIFY=` expressions.

## Dependencies
The file depends on evaluate calls, types, formatting, static data objects, symbol references, parser character blocks, and STL variant/vector/optional. It forward-declares `llvm::raw_ostream` and semantic symbols.

## Integration Points
Semantic analysis constructs these nodes after parsing and constraint checking. Folding and lowering consume them to determine storage, slicing, descriptor inquiries, and rank/corank. Traversal support in `traverse.h` knows how to walk each node defined here.

## Risks
The comments note that the representation relies on semantic constraints not fully expressible in the types, such as rank restrictions for array sections and coarray nesting. Pointer and allocatable components are not explicitly indirected here, so downstream lowering must account for descriptor and dereference semantics. Optional bounds and lengths must be interpreted according to Fortran defaults.

## Test/Build Signals
Useful tests include unparsing round trips, rank/corank and `LEN()` queries, coarray selector handling, substring folding, descriptor inquiry fields, and lowering of component, array, coarray, substring, and complex-part designators.
