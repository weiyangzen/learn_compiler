# Research: sources/llvm-project/flang/lib/Semantics/check-io.h

## Purpose

`check-io.h` declares `IoChecker`, Flang's semantic visitor for Fortran I/O statements and I/O-related parse-tree nodes. It tracks the current I/O statement kind, records which specifiers have appeared, records derived state flags, and declares helpers for required/prohibited specifier checks, definability checks, format validation support, namelist I/O validation, and I/O-list type restrictions.

## Important APIs/Data Structures

- `IoChecker : public virtual BaseChecker` is the visitor mixin used during semantic traversal.
- `Enter()` overloads initialize statement state for `Backspace`, `Close`, `Endfile`, `Flush`, `Inquire`, `Open`, `Print`, `Read`, `Rewind`, `Wait`, and `Write`.
- Many `Enter()` overloads consume parser nodes for specifiers and list items, such as `ConnectSpec`, `IoControlSpec`, `IoUnit`, `InputItem`, `OutputItem`, `MsgVariable`, and `StatVariable`.
- `Leave()` overloads perform statement-level validation and reset state.
- `Flag` is a local enum-set domain used for derived facts: internal unit, number unit, star unit, format form, known `ACCESS`/`STATUS` values, asynchronous/advance settings, and presence of a data list.
- `specifierSet_` is an `EnumSet<IoSpecKind>` used for duplicate detection and statement-specific legality checks.
- `GetConstExpr<R>()` folds parse-tree expressions through `evaluate::Fold()` and extracts scalar character constants or `int64_t` constants.

## Control Flow

Traversal begins with a statement-level `Enter()` that calls `Init(IoStmtKind)`, clearing all specifier and flag state for the new statement. Child-node `Enter()` callbacks call `SetSpecifier()` and often inspect resolved expressions to check constants, definability, scalar rank, type category, or I/O item legality. At statement exit, the matching `Leave()` method checks combinations of specifiers and flags, reports diagnostics through `SemanticsContext`, and calls `Done()` to return to `IoStmtKind::None`.

## Dependencies

- `flang/Common/enum-set.h` provides compact specifier and flag tracking.
- `flang/Parser/parse-tree.h` supplies all parser node types used in callback signatures.
- `flang/Semantics/semantics.h` supplies `BaseChecker` and `SemanticsContext`.
- `flang/Semantics/tools.h` supplies expression/symbol utility hooks used by the implementation.
- `common::IoSpecKind` and `common::IoStmtKind` define the shared I/O specifier and statement taxonomy.
- The implementation declared here also depends on evaluator APIs, format validation, definability analysis, and namelist metadata.

## Integration Points

`IoChecker` plugs into the generic semantic visitor through overload names and parse-tree types. It also bridges parser syntax to lower-level semantic data: it uses folded expressions for constant specifier validation, calls definability logic for output variables and status variables, checks namelist symbols, and records flags that later statement exits use to enforce Fortran constraints.

## Risks

- The class is stateful across nested callbacks; missing an `Init()`/`Done()` pair or adding a callback that calls `SetSpecifier()` outside I/O statement context can create false diagnostics or missed diagnostics.
- `GetConstExpr()` only handles string and `int64_t` extraction; extending specifier validation to other constant types requires care.
- `specifierSet_` detects duplicates by `IoSpecKind`, so parser nodes that map multiple syntactic forms to the same specifier must be intentionally handled.
- The header exposes many overloads; parser tree shape changes can require coordinated updates in both declaration and implementation.

## Test/Build Signals

Build signals include successful compilation of `check-io.cpp` against this declaration. Semantic tests should exercise duplicate specifiers, required/prohibited specifier pairs, invalid constant string values, unit classification, internal I/O exceptions, namelist I/O, and diagnostics for undefinable or illegal I/O list items.
