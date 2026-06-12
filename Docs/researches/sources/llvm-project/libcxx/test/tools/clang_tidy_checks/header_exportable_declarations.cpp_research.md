# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/header_exportable_declarations.cpp

## Purpose
Implements a clang-tidy check that prints using-declarations representing public declarations exportable from libc++ headers or modules.

## Important APIs/Data Structures
OptionEnumMapping<FileType>, header_exportable_declarations constructor/destructor, registerMatchers, check, helpers for qualified names, viable declarations, module detection, and declaration-context validation.

## Control Flow
Options determine Header/CHeader/module modes, filename regexes, skip/extra declarations. Matchers collect named declarations from relevant files or modules. check filters reserved names, non-viable declarations, module ownership, and duplicates, then prints using ::name lines. Destructor handles C header global declarations after all declarations are seen.

## Dependencies
Depends on clang-tidy, AST matchers, LLVM ArrayRef/StringRef, iostream, iterator, ranges, algorithm, set/string members from the header.

## Integration Points
Used by libc++ module/header generation tests to verify or synthesize exported declaration lists for std and std.compat.

## Risks
Output is side-effectful stdout/stderr, so ordering, duplicate handling, reserved-name filtering, and module ownership changes can perturb generated files. C headers are especially platform-sensitive.

## Test/Build Signals
Signals include clang-tidy stdout using-declarations, stderr duplicate/config errors, and module/header export tests comparing generated output.
