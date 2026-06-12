# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/SimplifySubscriptExprCheck.cpp

## Purpose
Implements simplification of container element access from `container.data()[i]` to `container[i]` for configured container types.

## Important APIs/Data Structures
Default `Types` include `std::basic_string`, `std::basic_string_view`, `std::vector`, `std::array`, and `std::span`. The matcher binds the `data()` member call as `call` and its member expression as `member`.

## Control Flow
The constructor parses `Types`; `registerMatchers` matches `arraySubscriptExpr` whose base is a `data()` member call on a configured type or pointer to such type. `check` skips macro-body expansions, diagnoses the member location, inserts `(*` and `)` for arrow access, and removes the `.data()` or `->data()` range to leave direct subscript syntax.

## Dependencies
Uses option utilities, AST context/matchers, and diagnostic fix-its.

## Integration Points
Registered as `readability-simplify-subscript-expr`; header provides C++ gate, option storage, and traversal policy.

## Risks
Arrow access requires wrapping the pointer expression before removing `->data()`. Macro-body expansions are skipped. Only configured types are considered, so custom containers require option configuration.

## Test/Build Signals
Tests should cover default containers, pointer and non-pointer bases, custom `Types`, macro bodies, and formatting of arrow-access fix-its.
