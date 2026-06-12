# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-nodiscard-gcc-unused.cpp

## Purpose
This test validates `modernize-use-nodiscard` with `[[gcc::warn_unused_result]]` as the configured replacement spelling.

## Important APIs/Data Structures
The only fixture is class `Foo`, whose four `bool` const methods are straightforward positive cases.

## Control Flow
The `%check_clang_tidy` invocation passes the replacement option. Each method must trigger a warning and a fix with the GCC scoped attribute.

## Dependencies
It depends on the clang-tidy harness, FileCheck regex escaping for brackets, and Clang parsing of the scoped GCC attribute.

## Integration Points
This file confirms that the check is not hard-coded to `[[nodiscard]]` or GNU `__attribute__`, and can emit vendor attribute spellings.

## Risks
The check could mishandle bracket escaping in diagnostics, place the attribute after declaration specifiers, or ignore the replacement setting.

## Test/Build Signals
Passing requires four expected messages and four fixes containing `[[gcc::warn_unused_result]]`.
