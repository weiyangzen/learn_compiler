# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/netbsd-core/GNUmakefile

## Purpose
Builds the fixture artifacts for the `netbsd-core` LLDB API test directory using the test-suite make variables declared in this file.

## Important APIs and Data Structures
Important build variables are `ARCH`, `PROGRAMS`, `EXECS`, `CORES`; targets are `all`, `clean`, `%.core`, `.PHONY`; referenced make variables are `shell uname -m`, `patsubst %,%.$(ARCH`, `PROGRAMS`, `patsubst %,%.core,$(EXECS`, `CORES`, `EXECS`, `ARCH`, `CC`.

## Control Flow
The default target builds saved NetBSD executables and matching `.core` files; pattern rules compile `%.$(ARCH)` binaries and run them under core-producing limits before test consumption.

## Dependencies
Dependencies include the listed NetBSD C sources, the host compiler, `ulimit -c unlimited`, and make variables `CORES`, `EXECS`, and `ARCH`.

## Integration Points
The makefile is an integration point between `lldbsuite` build orchestration and the local debugger fixture consumed by Python API tests.

## Risks
Risks are stale source-variable names, platform-specific build flags, dylib naming differences, and fixtures that build successfully but no longer stop or crash where the paired test expects.

## Test and Build Signals
The primary signal is a successful `self.build()` in the paired API test; secondary signals are the existence of expected executables, dylibs, or core files.
