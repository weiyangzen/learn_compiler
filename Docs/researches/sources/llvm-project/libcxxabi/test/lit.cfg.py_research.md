# Research: sources/llvm-project/libcxxabi/test/lit.cfg.py

## Purpose
Defines the libcxxabi test suite lit configuration entry point.

## Important APIs/Data Structures
Imports `os` and `libcxx.test.config`, then constructs `libcxx.test.config.Configuration(lit_config, config).configure()`.

## Control Flow
lit loads this file, builds the libc++ test configuration object, and applies substitutions/features for the suite.

## Dependencies
Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
Small changes can affect every libcxxabi test because this is the suite root configuration. It depends on lit-provided `lit_config` and `config` globals.

## Test/Build Signals
Failures appear during lit discovery/configuration rather than individual test execution.
