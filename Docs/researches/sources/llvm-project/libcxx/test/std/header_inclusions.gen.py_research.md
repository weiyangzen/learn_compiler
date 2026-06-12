# Research: sources/llvm-project/libcxx/test/std/header_inclusions.gen.py

## Purpose
This generator emits libc++ standard-header inclusion tests. It verifies that each public header defines its own expected header guard and includes mandatory transitive headers recorded by libc++ header metadata.

## Important APIs/data structures
The script imports `lit_header_restrictions`, `lit_header_undeprecations`, `public_headers`, and `mandatory_inclusions` from `libcxx.header_information`. It builds a `header_guard` helper that maps header names to `_LIBCPP_*` guard macros.

## Control flow
At runtime lit invokes the script with the libc++ utils directory. The script extends `sys.path`, imports header metadata, iterates over `public_headers`, constructs preprocessor checks for each header and mandatory includee, and prints generated `.compile.pass.cpp` test fragments.

## Dependencies
Direct dependencies are Python `sys` plus libc++ utility metadata; source-level lit annotations are No explicit lit directive was found in the file body..

## Integration points
The file is part of libc++ test generation: it produces compile tests consumed by the lit test suite and ties the standard header matrix to the implementation metadata in `libcxx.header_information`.

## Risks
Metadata drift can make the generated tests either miss a required inclusion or require an obsolete one. Header guard naming logic must match libc++ conventions, and `<cassert>` is intentionally special-cased because it has no guard.

## Test/build signals
A successful signal is that `%{python} %s %{libcxx-dir}/utils` emits valid tests and those generated tests compile for every public header under the active lit restrictions.
