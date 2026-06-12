# Research: sources/llvm-project/libcxx/test/std/double_include.gen.py

## Purpose
This generator emits split translation-unit tests that include every public libc++ header twice and link the objects, catching ODR, linkage, and include-self-sufficiency regressions.

## Important APIs/data structures
Primary APIs/data structures: `public_headers`, `lit_header_restrictions`, `lit_header_undeprecations`. Standard headers under test or support: `<{header}>`.

## Control flow
The script imports libc++ header metadata, iterates over `public_headers`, and prints one generated `.sh.cpp` test per header with two compile actions, one link action, and one run action.

## Dependencies
Includes: <{header}>. Lit directives: RUN: %{python} %s %{libcxx-dir}/utils; RUN: %{{cxx}} -c %s -o %t.first.o %{{flags}} %{{compile_flags}}; RUN: %{{cxx}} -c %s -o %t.second.o -DWITH_MAIN %{{flags}} %{{compile_flags}}; RUN: %{{cxx}} -o %t.exe %t.first.o %t.second.o %{{flags}} %{{link_flags}}; RUN: %{{run}}; REQUIRES: (gcc || clang). The Python path is extended from the lit-provided libc++ utilities directory before importing header metadata.

## Integration points
Integrated as a libc++ `generated double-include/linkage coverage for public headers` test under `test/std`, so lit discovers it through the directory structure and applies libc++ compile/link substitutions.

## Risks
The generator depends on utility metadata staying synchronized with the public header set and lit restriction maps.

## Test/build signals
Lit/build directives: RUN: %{python} %s %{libcxx-dir}/utils; RUN: %{{cxx}} -c %s -o %t.first.o %{{flags}} %{{compile_flags}}; RUN: %{{cxx}} -c %s -o %t.second.o -DWITH_MAIN %{{flags}} %{{compile_flags}}; RUN: %{{cxx}} -o %t.exe %t.first.o %t.second.o %{{flags}} %{{link_flags}}; RUN: %{{run}}; REQUIRES: (gcc || clang). Generator signal: the produced test stream must contain per-header split translation units and valid `%{cxx}`/`%{run}` commands.
