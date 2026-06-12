# Research: sources/llvm-project/libunwind/test/lit.cfg.py

## Purpose

This file is a canary that prevents users from running the libunwind test source directory directly with lit. Real configuration is expected to come from generated site configs in the build directory.

## Important APIs and Data Structures

It calls `lit_config.fatal` with guidance to use `<build>/bin/llvm-lit`.

## Control Flow

Any direct evaluation of this file immediately fails. Invocations through `llvm-lit` should use the configured `lit.site.cfg` instead and not execute this fatal path.

## Dependencies

It depends on lit's `lit_config` object being available. The build-side dependency is `CMakeLists.txt` generating the site configuration that points at the correct main config.

## Integration Points

It protects the testing workflow established by libunwind CMake and libc++/runtimes test infrastructure.

## Risks

If site configuration generation is wrong, users may hit this fatal even through intended paths. The file intentionally contains no test format or substitutions.

## Test and Build Signals

Correct signal is that normal `check-unwind` runs never fail here. Direct `lit sources/llvm-project/libunwind/test` should fail with the canary message.
