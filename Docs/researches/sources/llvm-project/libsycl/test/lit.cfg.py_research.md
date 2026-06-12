# Research: sources/llvm-project/libsycl/test/lit.cfg.py

## Purpose
This Python lit configuration defines how libsycl tests are discovered, compiled, run, and feature-gated.

## Important APIs/Data Structures
It sets suite metadata, suffixes, source/execution roots, environment filtering, substitutions such as `%sycl_options` and `%clangxx`, tool substitutions for `FileCheck`, `not`, and `sycl-ls`, plus available features derived from `sycl-ls` output.

## Control Flow
The config sanitizes environment variables, propagates selected paths, appends libsycl library/tool directories, resolves tools, runs `sycl-ls` in a temporary test environment, parses `[backend:device]` lines, validates allowed devices, and adds lit features like `any-device`.

## Dependencies
It depends on `lit`, LLVM lit helpers, configured paths such as `config.libsycl_obj_root`, `config.libsycl_libs_dir`, `config.libsycl_bin_dir`, and the `sycl-ls` executable.

## Integration Points
Tests use the substitutions and features defined here. The runtime discovery path through `sycl-ls` gates tests that require hardware or backend availability.

## Risks
`subprocess.check_output(..., shell=True)` on the resolved sycl-ls string can be sensitive to path quoting. The `available_devices` map currently only allows `level_zero:gpu`, so newly supported backends or CPU devices will be reported as unsupported until this config is updated.

## Test/Build Signals
A missing `sycl-ls` is fatal. A successful run produces lit features used by `REQUIRES: any-device` tests.
