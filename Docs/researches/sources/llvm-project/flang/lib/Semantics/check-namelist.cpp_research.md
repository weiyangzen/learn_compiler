# Research: sources/llvm-project/flang/lib/Semantics/check-namelist.cpp

## Purpose

`check-namelist.cpp` implements semantic checks for namelist declarations and a related `REDUCE` locality restriction. It enforces constraints on namelist group objects: they must not be assumed-size arrays, private objects must not appear in public namelists, and named constants are warned about as nonstandard namelist objects.

## Important APIs/Data Structures

- `NamelistChecker::Leave(const parser::NamelistStmt &)` iterates over each namelist group declaration and each object name in that group.
- `NamelistChecker::Leave(const parser::LocalitySpec::Reduce &)` walks reduced names and rejects symbols marked `InNamelist`.
- `parser::NamelistStmt` stores entries with a group `parser::Name` and a `std::list<parser::Name>` of object names.
- `Symbol` attributes and flags drive checks for `PUBLIC`, `PRIVATE`, named constants, assumed-size arrays, and namelist membership.

## Control Flow

For each namelist statement element, the checker first obtains the namelist group symbol. It then iterates each namelist object name, skipping unresolved symbols. Each resolved object is checked for assumed-size array status, public/private accessibility mismatch against the group, and named-constant usage.

For `LocalitySpec::Reduce`, the checker iterates the name list and examines each symbol's ultimate symbol. If the ultimate symbol has `Symbol::Flag::InNamelist`, it emits an error because that case is deliberately unsupported.

## Dependencies

- Includes `check-namelist.h`.
- Uses `flang/Semantics/tools.h` for helpers such as `IsAssumedSizeArray()` and `IsNamedConstant()`.
- Depends on parser name nodes carrying resolved `Symbol *` pointers.
- Emits diagnostics through `SemanticsContext`.

## Integration Points

This checker runs after name resolution has associated parser names with symbols and applied namelist flags. The public/private check integrates namelist declaration semantics with module accessibility attributes. The `REDUCE` locality check is placed here because it must observe the final `InNamelist` flag rather than raw syntax.

## Risks

- Named constants are currently warnings, not hard errors, using `UsageWarning::NamelistParameter`; this preserves extension behavior but can allow nonstandard code.
- The `REDUCE` restriction is described as an implementation limitation rather than a standard prohibition, so future support would require removing or refining that diagnostic.
- Diagnostics are skipped for unresolved symbols, making upstream name-resolution diagnostics important.

## Test/Build Signals

Tests should include namelist objects that are assumed-size arrays, private objects in public groups, `PARAMETER` objects in namelists with warning controls, and `REDUCE` locality specs naming namelist variables. Build coverage comes from `check-namelist.cpp` compiling into the Flang semantics library.
