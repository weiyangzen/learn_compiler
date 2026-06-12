# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/easily-swappable-parameters-ignore.cpp

## Purpose
This test verifies explicit ignore options for `bugprone-easily-swappable-parameters`, including ignored parameter names, unnamed parameters, exact type names, and type suffixes.

## Important APIs/Data Structures
The config ignores parameter names `""`, `Foo`, and `Bar`, and type suffix `T`. Fixture functions use `int`, structs `S`, `T`, and `MyT`.

## Control Flow
Functions are independent declaration/definition cases. The checker should split ranges around ignored parameters and suppress ranges whose parameters or types are ignored.

## Dependencies
The file depends on `%check_clang_tidy` and a custom `CheckOptions` block.

## Integration Points
It exercises option parsing for quoted empty parameter names, range construction after filtering, exact type ignore, and suffix-based type ignore.

## Risks
Incorrect filtering can hide real swappable ranges or warn on deliberately ignored API shapes. Quoting of the empty-name option is a subtle config detail.

## Test/Build Signals
The `RUN` line configures `MinimumLength: 2`, disables other suppressions, and expects warnings only for non-ignored ranges.
