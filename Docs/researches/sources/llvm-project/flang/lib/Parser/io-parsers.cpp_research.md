# Research: sources/llvm-project/flang/lib/Parser/io-parsers.cpp

## Purpose
This file implements parsers for Fortran I/O statements and FORMAT specifications, including OPEN, CLOSE, READ, WRITE, PRINT, WAIT, positioning statements, INQUIRE, FORMAT items, and edit descriptors.

## Important APIs/data structures
- I/O unit and spec parsers include `IoUnit`, `FileUnitNumber`, `ConnectSpec`, `CloseSpec`, `IoControlSpec`, `WaitSpec`, `PositionOrFlushSpec`, and `InquireSpec`.
- Statement parsers include `OpenStmt`, `CloseStmt`, `ReadStmt`, `WriteStmt`, `PrintStmt`, `WaitStmt`, `BackspaceStmt`, `EndfileStmt`, `RewindStmt`, `FlushStmt`, `InquireStmt`, and `FormatStmt`.
- Item parsers include `InputItem`, `OutputItem`, `InputImpliedDo`, and `OutputImpliedDo`.
- FORMAT parse-tree nodes live under `format::`, including `FormatSpecification`, `FormatItem`, `IntrinsicTypeDataEditDesc`, `DerivedTypeDataEditDesc`, and `ControlEditDesc`.

## Control flow
I/O statement parsers start from the statement keyword, parse parenthesized spec lists or legacy bare-unit forms, then parse optional input/output item lists. READ and WRITE have multiple alternatives to distinguish `UNIT`, `FMT`, parenthesized control specs, and old-style `READ format`. FORMAT parsing recursively parses parenthesized format item lists, optional unlimited format items, repeat counts, data edit descriptors, derived-type descriptors, control descriptors, character string descriptors, and nested groups.

## Dependencies
- Uses `basic-parsers.h`, `expr-parsers.h`, `misc-parsers.h`, `stmt-parser.h`, `token-parsers.h`, and `type-parser-implementation.h`.
- Depends on `characters.h` for character literal and Hollerith handling in FORMAT descriptors.
- Uses common expression-category parsers for scalar integer, character, and logical spec values.

## Integration points
- `ActionStmt` in `executable-parsers.cpp` references most I/O statement parsers.
- `ImplicitPartStmt` and `ExecutionPartConstruct` in `Fortran-parsers.cpp`/`executable-parsers.cpp` include `formatStmt`.
- Semantic analysis resolves syntactic ambiguities such as internal-file variables versus file-unit numbers and READ character formats.
- Feature gates cover nonstandard `NAME=`, carriage control, convert/dispose specifiers, leading comma I/O lists, abbreviated edit descriptors, additional `$` and backslash descriptors.

## Risks
- I/O specifier alternatives are heavily order-sensitive because unlabeled unit, format, and keyword forms can look similar.
- `Format` parses both labels and expressions; the `!"="_tok` guard prevents consuming keyword assignments incorrectly.
- FORMAT grammar accepts some extension or recovery forms so semantic validation can produce better diagnostics later.
- Spaces inside FORMAT descriptors are intentionally ignored in many places but not inside character strings.

## Test/build signals
- Parser tests should cover all I/O statements, keyword and positional specifiers, implied DO lists, internal-file ambiguity, and FORMAT nesting.
- Negative tests should check unknown I/O control spec recovery and edit descriptor diagnostics.
- Extension tests should verify feature-gated specifiers and FORMAT descriptors.
