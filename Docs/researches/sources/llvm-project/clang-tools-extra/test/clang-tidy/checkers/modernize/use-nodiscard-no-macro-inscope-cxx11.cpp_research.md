# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-nodiscard-no-macro-inscope-cxx11.cpp

## Purpose
This test ensures `modernize-use-nodiscard` can diagnose use of a custom replacement name even when the macro is not actually defined in the source.

## Important APIs/Data Structures
Class `Foo` has one candidate `bool f1() const`. A commented-out macro definition documents the intended but unavailable `CUSTOM_NO_DISCARD` spelling.

## Control Flow
The `RUN` line configures `ReplacementString: 'CUSTOM_NO_DISCARD'`. The test expects a warning but no `CHECK-FIXES` replacement, because the macro is not in scope.

## Dependencies
It depends on check option parsing and the check's ability to detect whether a configured macro-like replacement is available.

## Integration Points
The file probes the boundary between diagnostic generation and safe fix-it generation for custom macro spellings.

## Risks
Automatically inserting an undefined macro would produce uncompilable code. Suppressing the diagnostic entirely would hide a useful policy violation.

## Test/Build Signals
Passing means the warning names `CUSTOM_NO_DISCARD`, but no fix is required or checked.
