# Research: sources/llvm-project/compiler-rt/test/lsan/lit.common.cfg.py

## Purpose

This lit configuration file defines how the LeakSanitizer tests are discovered and run. It sets suffixes, substitutions, feature gates, environment handling, and target-specific exclusions for the surrounding test directory.

## Important APIs and Data Structures

The important API surface is lit configuration state rather than runtime C/C++ calls. It mutates fields and collections such as `test_source_root`, `name`, `target_os`, `clang_cflags`, `clang_cxxflags`, `unsupported`, `suffixes`, `substitutions`, `available_features`, `lit_config.fatal`, `config.available_features.add`, `config.substitutions.insert`, `config.substitutions.append`, `os`, and relies on lit-provided `config`, `default_config`, and substitution tables as shared data structures.

## Control Flow

lit imports this file during test discovery, then executes its configuration statements top to bottom. It sets config fields such as `test_source_root`, `name`, `clang_cflags`, `clang_cxxflags`, `unsupported`, `suffixes`, adds or removes available features, and may call helper functions from the common test configuration.

## Dependencies

Python imports/helpers: `os`, `re`, `lit.util`. It depends on lit-provided `config`, `default_config`, and compiler-rt substitution helpers supplied by parent configuration.

## Integration Points

The file is consumed by LLVM lit before individual tests run, so changes affect discovery, feature availability, substitutions, and environment for all tests under its directory. It integrates this subset with parent compiler-rt test configuration and target-specific sanitizer runtime builds.

## Risks

Concurrency/process behavior can be timing-sensitive and platform-dependent.

## Test and Build Signals

The primary signal is successful CMake/lit configuration evaluation for this file's directory.

## Source Notes

Top-level source cues were used for the purpose statement; no outside files were needed for this report.
