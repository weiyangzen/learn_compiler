# Research: sources/llvm-project/lldb/examples/lookup/Makefile

## Purpose
This Makefile builds the `lldb-lookup` example, a standalone LLDB SB API tool for resolving file addresses in a binary.

## Important APIs/Data Structures
The build variables mirror the functions example: `LEVEL`, `CXX_SOURCES`, `EXE`, `USE_LIBCPP`, `MY_OS`, `LLDB_BUILD_DIR`, `LD_EXTRAS`, and `FRAMEWORK_INCLUDES`. Darwin builds link `LLDB.framework`; non-Darwin builds link the LLDB Python/shared object path from `LLDB_BUILD_DIR`.

## Control Flow
The file assigns `main.cpp` as the only source and includes `../../test/make/Makefile.rules` for the actual build. The only local branching is the Darwin/non-Darwin LLDB linkage conditional.

## Dependencies
It depends on the LLDB test make system, libc++, LLDB headers and libraries, and a valid `LLDB_BUILD_DIR`. The Darwin default points at Xcode's shared frameworks.

## Integration Points
The produced executable links against LLDB and exercises the address-resolution logic implemented in `main.cpp`.

## Risks
The default LLDB framework path may be wrong for custom builds, and non-Darwin users must provide a usable `LLDB_BUILD_DIR`. Failures in shared make rules can obscure this file's simple role.

## Test/Build Signals
Running `make` should produce `lldb-lookup`. Functional validation is invoking it with a binary path and one or more file addresses and checking for resolved section-offset and symbol-context output.
