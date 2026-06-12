# Research: sources/llvm-project/libcxx/utils/libcxx/test/modules.py

## Purpose
This module generates lit test scripts that verify libc++ standard library module exports match header declarations.

## Important APIs and Data Structures
Policy dictionaries `SkipDeclarations`, `ExtraDeclarations`, and `ExtraHeader` tune clang-tidy comparisons for known exceptions and split-header cases. `module_test_generator` is a dataclass carrying temp prefix, module path, clang-tidy command/plugin, compiler, flags, and module name. Its methods emit lit `RUN:` lines.

## Control Flow
`write_test()` prints lit configuration, then iterates `module_headers`. For each header, `process_module_partition()` emits a temporary module partition including the header and corresponding `.inc` files, runs clang-tidy to list exported declarations, and appends the result to an aggregate file. `process_header()` emits a normal include translation unit, runs the same clang-tidy check with header-specific options, and diffs it against the module partition result. `process_module()` compares all partitions against the top-level module. `test_module()` imports the module and compiles a smoke test using all exported names.

## Dependencies
It imports `module_headers` and `header_restrictions` from `libcxx.header_information` and `dataclass`. The generated lit script depends on clang-tidy, the libc++ clang-tidy plugin, module `.inc` files, compiler module support, and shell tools such as `sort`, `cat`, and `diff`.

## Integration Points
This generator supports libc++ module validation tests. It connects header metadata, generated module source fragments, and the custom `libcpp-header-exportable-declarations` clang-tidy check.

## Risks
Skip and extra declaration tables are manual workarounds and can hide real module/header mismatches. Header restrictions must be kept in sync with generation of module interfaces. The emitted script is shell-heavy and assumes clang-tidy output stability after sorting. C headers require both `std` and `std.compat` partition files.

## Test/Build Signals
A generated lit test should require `has-clang-tidy`, import the requested module, and pass all `diff -u` comparisons between module partitions, headers, and top-level module declarations.
