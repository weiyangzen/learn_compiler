# Research: sources/llvm-project/flang/lib/Semantics/check-io.cpp

## Purpose

`check-io.cpp` implements semantic validation for Fortran I/O statements. It checks format statements and format expressions, validates constant specifier values, detects duplicate and incompatible specifiers, enforces required specifier relationships for each I/O statement kind, checks definability of I/O result variables, validates internal/external unit usage, and rejects illegal I/O-list item types such as unsafe derived types, assumed-rank objects, and bad namelist objects.

## Important APIs/Data Structures

- `FormatErrorReporter` adapts `common::FormatValidator` messages to `SemanticsContext::Say()` diagnostics, limiting the number of reported format errors.
- `Normalize()` uppercases character specifier values and trims trailing blanks before comparisons.
- `IoChecker::Enter()` overloads map parser specifier variants to `IoSpecKind`, set flags, fold constants, and run immediate validation.
- `IoChecker::Leave()` overloads perform complete statement-level checks for each statement kind.
- `LeaveReadWrite()` centralizes constraints shared by `READ` and `WRITE`.
- `SetSpecifier()` detects duplicate specifiers while ignoring callbacks outside active I/O statements.
- `CheckStringValue()` contains the accepted value tables for character specifiers such as `ACCESS`, `ACTION`, `ADVANCE`, `ROUND`, `STATUS`, and extensions like `CONVERT`.
- `FindUnsafeIoDirectComponent()` and `FindInaccessibleComponent()` recursively inspect derived-type components for defined-I/O requirements.

## Control Flow

Statement entry initializes the current `IoStmtKind` and clears `specifierSet_` and `flags_`. As the visitor descends, each specifier callback records presence and often records semantic facts: `UNIT` is classified as internal, numeric, or star; `FMT` is classified as label, star, assigned, or character; `ACCESS` and `STATUS` constants set flags used later; I/O lists mark `DataList`.

At statement exit, each `Leave()` method checks the Fortran constraints specific to that statement. For example, `OPEN` requires `UNIT` or `NEWUNIT`, prohibits both together, enforces `FILE` relationships for known `STATUS` values, and handles `RECL` requirements for direct versus stream access. `READ` and `WRITE` share `LeaveReadWrite()` then add direction-specific prohibitions and requirements.

I/O item validation happens while traversing input and output items. Input variables must be definable, must not be assumed-rank, and must have legal defined-I/O behavior. Output items reject BOZ literals and procedures before checking derived-type restrictions. Namelist I/O is checked at statement exit by finding the namelist control and walking its `NamelistDetails` objects.

## Dependencies

- Depends on `check-io.h` for class declarations and state.
- Uses `definable.h` and `WhyNotDefinable()` for variable definability diagnostics.
- Uses `flang/Common/format.h` and `common::FormatValidator` for FORMAT validation.
- Uses evaluator tools for folding constants, dynamic type inspection, expression analysis, storage rank, BOZ/procedure detection, and defined-I/O lookup.
- Uses parser tools for source locations, uppercase/lowercase handling, and parse-tree rewrites.
- Uses semantic symbol utilities for pure procedure detection, namelist details, derived type scopes, accessibility, C pointer exceptions, and index-variable redefinition checks.

## Integration Points

This checker is a major front-end gate before lowering I/O constructs. It rewrites integer-variable `IoUnit` parse-tree alternatives into expression-based units to simplify lowering. It also attaches declarations to diagnostics for bad symbols, records errors on namelist symbols to avoid repeats, and respects language feature and usage-warning switches from `SemanticsContext`.

## Risks

- The I/O checker is heavily state-driven; forgetting to set a flag when adding a new specifier can break later statement-level rules.
- Some diagnostics depend only on folded constants, so nonconstant specifier values cannot be fully validated here.
- `IoUnit` mutates the parse tree after generic resolution; this is useful for lowering but risky if other passes assume the original alternative.
- Derived-type recursion is guarded by visited sets, but subtle defined-I/O or accessibility rule changes can affect recursive component walks.
- Several default-character-kind paths for kind 2 and 4 format validation are TODO placeholders, so non-default character kind validation may be incomplete.

## Test/Build Signals

Useful tests include FORMAT statement diagnostics, constant and nonconstant `FMT=` expression handling, duplicate specifier errors, pure-subprogram external I/O errors, invalid `OPEN`/`CLOSE`/`READ`/`WRITE` specifier combinations, internal-file rules, `IOMSG` warning behavior, namelist input/output checks, derived-type I/O with private or pointer/allocatable components, and parse/lowering tests that rely on normalized integer `UNIT` representation.
