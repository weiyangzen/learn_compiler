# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_ignorelist.txt

## Purpose
This resource file is the default HWAddressSanitizer ignorelist placeholder. It documents the mechanism for turning off instrumentation for selected functions or source files.

## Important APIs/Data Structures
There is no code API. The important pattern syntax shown is `fun:*bad_function_name*` and `src:file_with_tricky_code.cc`, matching sanitizer ignorelist conventions.

## Control Flow
There is no runtime control flow in this file. It is consumed by compiler/build tooling when supplied as a sanitizer ignorelist.

## Dependencies
The file depends on the compiler's sanitizer ignorelist parser. `CMakeLists.txt` installs it as the `hwasan_ignorelist` compiler-rt resource.

## Integration Points
The build integrates this file through `add_compiler_rt_resource_file(hwasan_ignorelist hwasan_ignorelist.txt hwasan)`. Users can supply ignorelists with `-fsanitize-ignorelist=<path>`.

## Risks
The file warns that disabling instrumentation should be used with care, since ignored functions or sources reduce HWASan coverage and can hide memory bugs.

## Test/Build Signals
The main build signal is successful resource installation. Functional validation comes from compiler tests that verify ignorelist behavior, though this file itself contains only comments and examples.
