# Research: sources/llvm-project/libcxx/test/extensions/clang/clang_modules_include.gen.py

## Purpose
`clang_modules_include.gen.py` generates compile-only tests that include every libc++ public header with Clang C++ modules enabled.

## Important APIs/Data Structures
Important APIs/data structures are `public_headers`, `lit_header_restrictions`, `lit_header_undeprecations`, `sys.path` extension to libc++ utilities, and the generated `import_std.compile.pass.mm` test.

## Control Flow
The script imports header metadata from the libc++ utility directory, loops over public headers, and prints one generated compile test per header plus an Objective-C++ `@import std` case.

## Dependencies
Direct dependencies are Python `sys`, the utility module `libcxx.header_information`, Clang module flags, and lit substitutions for compiler, flags, and module cache.

## Integration Points
It integrates the extensions/clang test directory with public header metadata so module-include coverage stays synchronized with the header list.

## Risks
Risks include platform feature restrictions becoming stale, utility module import failure, and generated tests inheriting header-specific restrictions incorrectly.

## Test/Build Signals
Signals are `RUN: %{{cxx}} %s %{{flags}} %{{compile_flags}} -fmodules -fcxx-modules -fmodules-cache-path=%t -fsyntax-only`, `RUN: %{{cxx}} %s %{{flags}} %{{compile_flags}} -fmodules -fcxx-modules -fmodules-cache-path=%t -fsyntax-only`, `REQUIRES: clang-modules-build`, successful generator execution, and generated compile-only tests passing with `-fmodules -fcxx-modules`.
