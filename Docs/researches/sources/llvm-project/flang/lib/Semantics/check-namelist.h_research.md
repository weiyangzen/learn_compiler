# Research: sources/llvm-project/flang/lib/Semantics/check-namelist.h

## Purpose

`check-namelist.h` declares `NamelistChecker`, the semantic visitor that validates Fortran `NAMELIST` declarations and one locality interaction involving `REDUCE`. The header exposes only the checker interface and stores the shared semantic context.

## Important APIs/Data Structures

- `NamelistChecker : public virtual BaseChecker` participates in the common semantic checker visitor.
- `NamelistChecker(SemanticsContext &context)` captures diagnostics and symbol context.
- `void Leave(const parser::NamelistStmt &)` validates namelist group objects after name resolution.
- `void Leave(const parser::LocalitySpec::Reduce &)` validates that namelist variables are not used in a supported locality case.
- The checker holds only `SemanticsContext &context_`.

## Control Flow

The visitor invokes the `Leave()` methods after relevant parser subtrees have been resolved. For a namelist statement this means group names and group-object names should already carry symbol pointers. For a `REDUCE` locality spec, symbols should have already received namelist-related flags, which is why the check lives in this semantic checker rather than earlier name resolution.

## Dependencies

- Includes `flang/Parser/parse-tree.h` for `NamelistStmt` and `LocalitySpec::Reduce`.
- Includes `flang/Semantics/semantics.h` for the checker base and context.
- The implementation depends on semantic tools such as assumed-size detection and symbol flags.

## Integration Points

`NamelistChecker` is integrated by visitor overload dispatch. It relies on resolve-names and symbol attribution running before its leave hooks, especially for `Name::symbol`, namelist accessibility, and the `InNamelist` flag used by the `REDUCE` check.

## Risks

- If symbol resolution leaves `Name::symbol` unset, this checker intentionally skips those entries, so prior diagnostics must cover unresolved names.
- The checker is narrow and assumes namelist membership flags have already been applied before locality checks.
- Any future namelist constraint requiring expression or type detail would need additional includes and helper dependencies beyond this header.

## Test/Build Signals

Build coverage is supplied by compiling the semantics checker aggregation. Semantic tests should cover assumed-size namelist objects, public namelist groups containing private objects, parameters in namelists, and use of namelist variables in `REDUCE` locality specs.
