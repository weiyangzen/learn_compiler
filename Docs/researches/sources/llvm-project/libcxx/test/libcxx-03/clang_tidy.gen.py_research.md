# Research: sources/llvm-project/libcxx/test/libcxx-03/clang_tidy.gen.py

## Purpose
Generates clang-tidy shell tests for all public C++03 libc++ headers using libc++ custom tidy checks. This report is scoped only to this listed source file, which is a generator test.

## Important APIs/Data Structures
Direct includes or include templates: `<{header}>`. Important Python inputs are `public_headers`, `lit_header_restrictions`, and `lit_header_undeprecations` from `libcxx.header_information`.

## Control Flow
Lit invokes the Python script with the libc++ utils directory. The script extends `sys.path`, imports header metadata, iterates `public_headers`, and prints split-file test fragments with per-header restrictions and generated includes.

## Dependencies
Lit directives: `RUN: %{{clang-tidy}} %s --warnings-as-errors=* -header-filter=.* --config-file=%{{libcxx-dir}}/.clang-tidy --load=%{{test-tools-dir}}/clang_tidy_checks/libcxx-tidy.plugin -- -Wweak-vtables %{{compile_flags}} -fno-modules`. Header dependencies are visible from includes: `<{header}>`. The generator depends on the libc++ utils package passed by `%{libcxx-dir}/utils`.

## Integration Points
Integrates with libc++ generated-test infrastructure so public header metadata drives broad header coverage. It contributes coverage from `sources/llvm-project/libcxx/test/libcxx-03` without requiring analysis of neighboring files beyond the named includes and lit metadata visible in this source.

## Risks
The main risk is that a narrow compatibility or internal-helper contract changes silently because the file is small and configuration-dependent.

## Test/Build Signals
Passing means the generator emits valid split-file tests for the current public header metadata. The listed REQUIRES, UNSUPPORTED, XFAIL, RUN, FILE_DEPENDENCIES, and ADDITIONAL_COMPILE_FLAGS lines define the expected build signal.
