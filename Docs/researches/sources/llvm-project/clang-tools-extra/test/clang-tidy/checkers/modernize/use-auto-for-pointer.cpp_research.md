# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-auto-for-pointer.cpp

## Purpose
This file tests pointer-like edge cases in `modernize-use-auto`, especially how `RemoveStars` affects function pointers, array pointers, and member function pointers.

## Important APIs/Data Structures
The examples include a pointer to function pointer initialized by `static_cast<void (**)()>`, a pointer to array initialized by `new int[10][2]`, and a member function pointer inside local class `A`. The relevant configurations are `RemoveStars: true` and `RemoveStars: false`.

## Control Flow
Two `RUN` lines execute the same source with different check suffixes. Each declaration expects one diagnostic, but the fix differs between `auto f1` and `auto *f1` style depending on whether stars are removed.

## Dependencies
The file is self-contained and uses only compiler syntax for pointer declarators. It depends on the checker's declarator analysis rather than standard library declarations.

## Integration Points
It integrates option-dependent fix generation with complex declarators that are not simple object pointers. It provides a narrow regression target for source rewriting around pointer syntax.

## Risks
The checker can emit misleading or invalid `auto *` for function pointers and member pointers because the star does not always describe an ordinary object pointer. Array pointer declarators are similarly fragile when rewritten textually.

## Test/Build Signals
The `RUN` lines invoke `%check_clang_tidy` twice with `REMOVE` and default suffixes. Passing requires the expected warning and distinct `CHECK-FIXES-REMOVE` versus `CHECK-FIXES` output.
