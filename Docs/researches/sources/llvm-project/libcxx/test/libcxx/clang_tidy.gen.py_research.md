# Research: sources/llvm-project/libcxx/test/libcxx/clang_tidy.gen.py

## Purpose
Generates per-public-header clang-tidy test shards for libc++ custom clang-tidy checks.

## Important APIs/Data Structures
Imports `lit_header_restrictions`, `lit_header_undeprecations`, and `public_headers` from `libcxx.header_information`; emits `//--- header.sh.cpp` sections with clang-tidy RUN lines.

## Control Flow
The script appends the passed utils directory to `sys.path`, iterates public headers, and prints a generated test fragment that includes each header under clang-tidy with libc++ plugin checks loaded.

## Dependencies
Requires `has-clang-tidy`, is unsupported with GCC, and is run by lit as `%{python} %s %{libcxx-dir}/utils`.

## Integration Points
Connects header metadata to clang-tidy coverage, allowing one generator to track all public libc++ headers.

## Risks
Generation depends on the metadata module path passed by lit. Header-specific restrictions and undeprecations are blindly interpolated, so malformed metadata affects generated tests.

## Test/Build Signals
Build signal is generated output consumed by lit; clang-tidy is invoked with warnings as errors, a libc++ config, plugin load path, flags, and modules disabled.
