# Research: sources/llvm-project/libcxx/test/libcxx-03/transitive_includes.gen.py

## Purpose
This file generates trace-includes based tests that pin public C++ header transitive include sets. It belongs to the libc++ test-suite infrastructure portion of the requested subset.

Source intent cues:
- Test that we don't remove transitive includes of public C++ headers in the library accidentally.
- When we remove a transitive public include, clients tend to break because they don't always
- properly include what they use. Note that we don't check which system (C) headers are
- included transitively, because that is too unstable across platforms, and hence difficult
- to test for.
- This is not meant to block libc++ from removing unused transitive includes

## Important APIs/Data Structures
- local functions/helpers: `print`, `sorted`.

Observed includes:
- `{header}`

## Control Flow
The generator imports libc++ utility modules, enumerates relevant standard headers or partitions, formats per-header test fragments, and prints/generated lit tests with embedded RUN lines.

## Dependencies
Included headers/local helpers: `{header}`.
Lit directives and feature gates: `// RUN: mkdir %t` `// RUN: echo "#include <{header}>" | %{{cxx}} -xc++ - %{{flags}} %{{compile_flags}} --trace-includes -fshow-skipped-includes --preprocess > /dev/null 2> %t/trace-includes.{normalized_header}.txt` `// RUN: %{{python}} %{{libcxx-dir}}/test/libcxx/transitive_includes/to_csv.py {' '.join(all_traces)} > %{{libcxx-dir}}/test/libcxx/transitive_includes/%{{cxx_std}}.csv` `// UNSUPPORTED: no-localization, no-wide-characters, no-threads, no-filesystem, libcpp-has-no-experimental-tzdb` `// ADDITIONAL_COMPILE_FLAGS: -fno-modules` `// UNSUPPORTED: gcc` `// UNSUPPORTED: transitive-includes-disabled` `// UNSUPPORTED: LIBCXX-FREEBSD-FIXME`.

## Integration Points
Integrates with libc++ generated-test infrastructure; the emitted tests become lit-visible coverage for headers/modules rather than a standalone library component.

## Risks
- lit feature gating must stay aligned with platform, ABI, hardening, exception, and threading support.
- generator output can drift when header inventories, module partitions, or trace formats change.

## Test/Build Signals
This is a shell-lit test: success depends on the scripted compile/link/run commands completing as written. Assertion/static assertion count observed in the source: `0`.

Lit/source directives:
- // RUN: mkdir %t
- // RUN: echo "#include <{header}>" | %{{cxx}} -xc++ - %{{flags}} %{{compile_flags}} --trace-includes -fshow-skipped-includes --preprocess > /dev/null 2> %t/trace-includes.{normalized_header}.txt
- // RUN: %{{python}} %{{libcxx-dir}}/test/libcxx/transitive_includes/to_csv.py {' '.join(all_traces)} > %{{libcxx-dir}}/test/libcxx/transitive_includes/%{{cxx_std}}.csv
- // UNSUPPORTED: no-localization, no-wide-characters, no-threads, no-filesystem, libcpp-has-no-experimental-tzdb
- // ADDITIONAL_COMPILE_FLAGS: -fno-modules
- // UNSUPPORTED: gcc
- // UNSUPPORTED: transitive-includes-disabled
- // UNSUPPORTED: LIBCXX-FREEBSD-FIXME
- // UNSUPPORTED: FROZEN-CXX03-HEADERS-FIXME
- // RUN: mkdir %t
- // RUN: %{{cxx}} %s %{{flags}} %{{compile_flags}} --trace-includes -fshow-skipped-includes --preprocess > /dev/null 2> %t/trace-includes.txt
- // RUN: %{{python}} %{{libcxx-dir}}/test/libcxx/transitive_includes/to_csv.py %t/trace-includes.txt > %t/actual_transitive_includes.csv
- // RUN: cat %{{libcxx-dir}}/test/libcxx/transitive_includes/%{{cxx_std}}.csv | awk '/^{escaped_header} / {{ print }}' > %t/expected_transitive_includes.csv
- // RUN: diff -w %t/expected_transitive_includes.csv %t/actual_transitive_includes.csv
