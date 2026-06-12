# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/fs.filesystem.synopsis/enable_borrowed_range.compile.pass.cpp

## Purpose
This synopsis-level filesystem test checks declarations and type traits promised by `<filesystem>` for `enable_borrowed_range.compile.pass.cpp`. It is focused on compile-time conformance rather than runtime filesystem mutation.

Standard synopsis cues from the file: `<filesystem>` `template <>` `inline constexpr bool ranges::enable_borrowed_range<filesystem::directory_iterator> = true;` `template <>` `inline constexpr bool ranges::enable_borrowed_range<filesystem::recursive_directory_iterator> = true;`.

## Important APIs/data structures
Important APIs/data structures include local test routines `test`.

## Control flow
Control flow is mostly compile-time: trait checks instantiate the relevant declarations, while any `main` only calls a small `test` helper or returns after static assertions pass.

## Dependencies
direct includes `<filesystem>`, `<ranges>`.

## Integration points
It integrates at the `<filesystem>` synopsis boundary, catching declaration, trait, and ranges customization regressions before operation-level tests run.

## Risks
compile-only coverage can miss runtime behavior, but it is sensitive to namespace, typedef, and trait regressions.

## Test/build signals
lit directives: UNSUPPORTED: c++03, c++11, c++14, c++17; UNSUPPORTED: no-filesystem; 3 assertion-style checks in 32 source lines; primary signal is successful compilation under the enabled standard modes.
