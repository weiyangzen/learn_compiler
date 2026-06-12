# Research: sources/llvm-project/compiler-rt/test/lit.common.cfg.py

## Purpose

This lit configuration file defines how the compiler-rt sanitizer test tests are discovered and run. It sets suffixes, substitutions, feature gates, environment handling, and target-specific exclusions for the surrounding test directory.

## Important APIs and Data Structures

The important API surface is lit configuration state rather than runtime C/C++ calls. It mutates fields and collections such as `target_os`, `recursiveExpansionLimit`, `test_format`, `cxx_mode_flags`, `debug_info_flags`, `target_arch`, `compiler_rt_libdir`, `compiler_id`, `netbsd_noaslr_prefix`, `netbsd_nomprotect_prefix`, `compile_wrapper`, `darwin_run_wrapper`, `expect_crash`, `darwin_os_version`, and relies on lit-provided `config`, `default_config`, and substitution tables as shared data structures.

## Control Flow

lit imports this file during test discovery, then executes its configuration statements top to bottom. It sets config fields such as `recursiveExpansionLimit`, `test_format`, `cxx_mode_flags`, `debug_info_flags`, `compiler_rt_libdir`, `netbsd_noaslr_prefix`, `netbsd_nomprotect_prefix`, `compile_wrapper`, `darwin_run_wrapper`, `expect_crash`, adds or removes available features, and may call helper functions from the common test configuration.

## Dependencies

Python imports/helpers: `os`, `platform`, `re`, `shlex`, `subprocess`, `json`, `lit.formats`, `lit.util`, `mmap`. It depends on lit-provided `config`, `default_config`, and compiler-rt substitution helpers supplied by parent configuration.

## Integration Points

The file is consumed by LLVM lit before individual tests run, so changes affect discovery, feature availability, substitutions, and environment for all tests under its directory. It integrates this subset with parent compiler-rt test configuration and target-specific sanitizer runtime builds.

## Risks

Concurrency/process behavior can be timing-sensitive and platform-dependent. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

The primary signal is successful CMake/lit configuration evaluation for this file's directory.

## Source Notes

Top-level source cues were used for the purpose statement; no outside files were needed for this report.
