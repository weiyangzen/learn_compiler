# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/DanglingHandleCheck.cpp

Purpose
- Implements `bugprone-dangling-handle`, warning when handle/view types such as `std::string_view` or `std::span` outlive temporary or local values.

Important APIs/data structures
- Options: `HandleClasses`; internal matcher `IsAHandle`; helper matchers `handleFrom`, `handleFromTemporaryValue`, container kind matchers, and `makeContainerMatcher`.

Control flow
- Constructor parses handle class list; `registerMatchers()` delegates to variable/assignment/container and return matchers; `check()` reports that the handle type outlives its value.

Dependencies
- Depends on tidy option utilities, ASTContext, ASTMatchers, and C++ record/constructor/conversion semantics.

Integration points
- Registered as `bugprone-dangling-handle`; C++-only.

Risks
- Temporary detection is matcher-based and incomplete for constructors/emplace/map insertions noted in comments; lambda returns are temporarily suppressed to avoid false positives; configurable names must match qualified record declarations.

Test/build signals
- Tests should cover string_view/span construction from temporaries, assignment, container push/insert/resize/operator[], returning locals/temporaries, conditional temporaries, custom handle classes, and false-positive suppressions.
