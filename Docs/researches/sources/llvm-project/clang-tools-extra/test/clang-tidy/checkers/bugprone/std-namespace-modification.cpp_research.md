# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/std-namespace-modification.cpp

## Purpose
This file is the main regression fixture for `bugprone-std-namespace-modification`. It distinguishes forbidden modifications of `std` and `posix` from allowed standard-library customizations involving program-defined types.

## Important APIs/Data Structures
The fixture includes a simulated system header, ordinary namespaces, `std`/`posix` namespace blocks, `MyError`, standard-like templates such as `is_error_code_enum`, `swap`, `tuple`, `less`, `hash`, `numeric_limits`, and user-defined types including `SpaceA::SpaceB::MapKey`, `ranges::detail::diffmax_t`, and `Bar<T>`.

## Control Flow
There is no runtime flow. The test proceeds through declarations: direct namespace members, nested namespaces, empty namespace blocks, static assertions, explicit specializations, member function/class template specializations, qualified `std::hash` specializations, aliases, and template-dependent user-defined types.

## Dependencies
The RUN line uses `%check_clang_tidy -std=c++17-or-later` and adds `-isystem %S/../Inputs/Headers` for the simulated system declarations.

## Integration Points
The fixture validates namespace ownership, reserved namespace detection, notes pointing to namespace openings, allowed customization rules, parameter-pack inspection, aliases to non-program-defined types, nested standard declarations, and dependent template arguments.

## Risks
The check must avoid warning on legitimate specializations for user-defined types while still warning for builtins, standard types, aliases, and `std::vector<T>` specializations. Diagnostic notes are source-location sensitive.

## Test/Build Signals
Passing means all `CHECK-MESSAGES` warnings and notes match, including no-warning cases for empty namespace blocks and allowed customizations.
