# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-auto-new.cpp

## Purpose
This file tests `modernize-use-auto` for declarations initialized by `new` with the default star-preserving behavior. It ensures explicit pointer types are replaced by `auto *` or related forms when safe.

## Important APIs/Data Structures
The fixtures define `MyType`, `MyDerivedType`, local `SType`, typedef `int_p`, array-new expressions, pointer-to-pointer declarations, direct initialization, multiple declarator lists, qualifiers, and existing `auto` declarations. The checker option is `MinTypeNameLength: 0`.

## Control Flow
The checker runs over safe direct `new` initializations and expects fixes like `auto *a_new = new MyType()`. It avoids cases where `new MyDerivedType` initializes `MyType *`, where `void *` erases the allocated type, where declarator complexity is too high, or where only some declarators have initializers.

## Dependencies
The file is self-contained and runs with `-frtti`. It relies on use-auto's semantic comparison of declared pointer type and `new` expression type.

## Integration Points
It integrates new-expression matching, qualifiers, array allocation, direct initialization, multiple declarators, and typedef desugaring. It complements the remove-stars variant by verifying pointer markers are preserved.

## Risks
Incorrect rewrites can change deduced type for derived-to-base or `void *` initializations. Multiple declarator lists and typedef pointers can also produce invalid or ambiguous `auto *` output if not handled carefully.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy` with `modernize-use-auto.MinTypeNameLength: '0'` and `-frtti`. Passing requires exact `auto *`, `auto **`, and qualifier-preserving fixes.
