# Research: sources/llvm-project/clang/test/Modules/Inputs/odr_using_dependent_name/foo.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/odr_using_dependent_name/foo.h`
Template `bar` with `using Ty = int;`, and template `foo : bar<T>` using dependent `Ty` then declaring `baz(Ty)`. Role is dependent-using-name import test.
