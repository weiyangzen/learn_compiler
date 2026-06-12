# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-using.cpp

## Purpose
This is the main regression test for `modernize-use-using`, validating conversion of C and C++ `typedef` declarations into C++ `using` aliases across a wide range of declarator syntax.

## Important APIs/Data Structures
The file defines many aliases over primitive types, classes, member pointers, function pointers, arrays, templates, dependent names, anonymous structs/unions/enums, injected class names, attributes, macro-involved types, and commented declarators. Support classes include `Class`, `Iterable`, `Test<T>`, `TwoArgTemplate`, `S`, `Q`, `T`, `Variadic`, and multiple issue-specific namespaces.

## Control Flow
There is almost no runtime flow. The test proceeds through typedef shapes: simple aliases, function/member pointers, nested class typedefs, multi-declarators, macros, elaborated types, anonymous records, namespace/class scopes, template instantiations, non-type template arguments, dependent `template` keywords, variadics, extern linkage, local typedefs, lambda-local typedefs, arrays/references/functions, attributes, and comment preservation.

## Dependencies
The RUN line invokes `%check_clang_tidy` with `-fno-delayed-template-parsing` and an `-isystem` include path. It includes `modernize-use-using.h` to test interaction with typedef impact from another file.

## Integration Points
It integrates with the check's declarator parsing, source-range construction, macro awareness, attribute preservation, multi-declarator splitting, local-scope rewriting, and comment retention. It also interacts with external headers to ensure changes in included declarations are accounted for safely.

## Risks
Typedef syntax is difficult to rewrite correctly. Risks include broken pointer/member-pointer/function declarators, lost comments, bad attribute placement, incorrect aliases for later declarators in a multi-declaration, and unsafe macro rewrites.

## Test/Build Signals
The file is dense with `CHECK-MESSAGES` and `CHECK-FIXES`. Passing signals include exact `using name = type;` output, preserved comments and attributes, correct splitting of multi-declarators, selective no-fix behavior for unsupported arrays with macro bounds, and diagnostics in local, extern, and template contexts.
