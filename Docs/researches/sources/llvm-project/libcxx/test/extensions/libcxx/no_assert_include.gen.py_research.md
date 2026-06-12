# Research: sources/llvm-project/libcxx/test/extensions/libcxx/no_assert_include.gen.py

## Purpose
Generates compile tests ensuring public C++ headers other than cassert do not accidentally expose the assert macro. This report is scoped only to this listed source file, which is a generator test.

## Important APIs/Data Structures
Direct includes or include templates: `<{header}>`. Important Python inputs are `public_headers`, `lit_header_restrictions`, and `lit_header_undeprecations` from `libcxx.header_information`.

## Control Flow
Lit invokes the Python script with the libc++ utils directory. The script extends `sys.path`, imports header metadata, iterates `public_headers`, and prints split-file test fragments with per-header restrictions and generated includes.

## Dependencies
No explicit lit directives are present in this file. Header dependencies are visible from includes: `<{header}>`. The generator depends on the libc++ utils package passed by `%{libcxx-dir}/utils`.

## Integration Points
Integrates with libc++ generated-test infrastructure so public header metadata drives broad header coverage. It contributes coverage from `sources/llvm-project/libcxx/test/extensions/libcxx` without requiring analysis of neighboring files beyond the named includes and lit metadata visible in this source.

## Risks
The main risk is that a narrow compatibility or internal-helper contract changes silently because the file is small and configuration-dependent.

## Test/Build Signals
Passing means the generator emits valid split-file tests for the current public header metadata.
