# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-scope-lock-warn-on-using-and-typedef-false.cpp

## Purpose
This test verifies `modernize-use-scoped-lock` suppresses diagnostics for aliases when `WarnOnUsingAndTypedef` is disabled.

## Important APIs/Data Structures
The fixture includes `<mutex>` and alias forms for `std::lock_guard`, such as `using` and `typedef`, used to instantiate locks.

## Control Flow
The check runs with an option disabling alias warnings. The absence of `CHECK-MESSAGES` indicates the file expects no diagnostics for those alias-based lock guards.

## Dependencies
It depends on `<mutex>`, C++17-or-later scoped lock availability, and check option parsing.

## Integration Points
The file tests alias detection and option-based filtering in the scoped-lock modernization check.

## Risks
If alias warnings are emitted despite the option, projects using type aliases would get unwanted churn. If the option suppresses too broadly, direct `std::lock_guard` cases elsewhere could be missed.

## Test/Build Signals
Passing means the configured `%check_clang_tidy` runs without any expected warning lines.
