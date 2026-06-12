# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/easily-swappable-parameters-len2.cpp

## Purpose
This is the broad C++ baseline for `bugprone-easily-swappable-parameters` with `MinimumLength: 2` and implicit conversions disabled.

## Important APIs/Data Structures
Fixtures include declarations, allocation helpers, overloaded operators, function objects, variadics, placement `operator new`, redeclarations, templates and explicit specializations, typedef chains, qualifiers, references, arrays, complex typedef syntax, templates/alias templates, member typedefs, function pointers, and address-space attributes.

## Control Flow
The file is mostly declaration-driven. A few bodies use `assert` or call functions only to instantiate templates or prove that call-site instantiations are not treated as user-written definitions.

## Dependencies
It defines a minimal `std::size_t` and `assert` macro and uses `%check_clang_tidy` with a custom config.

## Integration Points
It is a core integration surface for range detection, binary-operator exclusions, variadic exclusions, redeclaration parameter names, type alias canonicalization, template specialization handling, reference binding-kind notes, array/function-pointer special cases, and attributes.

## Risks
This file has many fragile diagnostics and notes. Any change to type printing, range splitting, or qualifier equivalence can affect a large number of expectations.

## Test/Build Signals
The `RUN` line disables implicit conversion and qualifier mixing while requiring length two. Passing requires warnings, notes, and no-warning controls to match across the large matrix.
