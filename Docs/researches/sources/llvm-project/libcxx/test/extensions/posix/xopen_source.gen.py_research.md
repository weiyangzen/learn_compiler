# Research: sources/llvm-project/libcxx/test/extensions/posix/xopen_source.gen.py

## Purpose
Generates compile tests that include every public libc++ header under _XOPEN_SOURCE values 500, 600, and 700. This report is scoped only to this listed source file, which is a generator test.

## Important APIs/Data Structures
Direct includes or include templates: `<{header}>`. Important Python inputs are `public_headers`, `lit_header_restrictions`, and `lit_header_undeprecations` from `libcxx.header_information`.

## Control Flow
Lit invokes the Python script with the libc++ utils directory. The script extends `sys.path`, imports header metadata, iterates `public_headers`, and prints split-file test fragments with per-header restrictions and generated includes.

## Dependencies
Lit directives: `ADDITIONAL_COMPILE_FLAGS: -D_XOPEN_SOURCE={version}`, `ADDITIONAL_COMPILE_FLAGS: -fno-modules`. Header dependencies are visible from includes: `<{header}>`. The generator depends on the libc++ utils package passed by `%{libcxx-dir}/utils`.

## Integration Points
Integrates with libc++ generated-test infrastructure so public header metadata drives broad header coverage. It contributes coverage from `sources/llvm-project/libcxx/test/extensions/posix` without requiring analysis of neighboring files beyond the named includes and lit metadata visible in this source.

## Risks
The main risk is that a narrow compatibility or internal-helper contract changes silently because the file is small and configuration-dependent.

## Test/Build Signals
Passing means the generator emits valid split-file tests for the current public header metadata. The listed REQUIRES, UNSUPPORTED, XFAIL, RUN, FILE_DEPENDENCIES, and ADDITIONAL_COMPILE_FLAGS lines define the expected build signal.
