# Research: sources/llvm-project/compiler-rt/test/hwasan/lit.cfg.py

## Purpose

This lit configuration file defines how the HWAddressSanitizer tests are discovered and run. It sets suffixes, substitutions, feature gates, environment handling, and target-specific exclusions for the surrounding test directory.

## Important APIs and Data Structures

The important API surface is lit configuration state rather than runtime C/C++ calls. It mutates fields and collections such as `name`, `test_source_root`, `target_arch`, `suffixes`, `unsupported`, `substitutions`, `available_features`, `config.available_features.add`, `config.substitutions.append`, `llvm_config.add_tool_substitutions`, `os`, `lit.llvm`, `lit.llvm.subst`, and relies on lit-provided `config`, `default_config`, and substitution tables as shared data structures.

## Control Flow

lit imports this file during test discovery, then executes its configuration statements top to bottom. It sets config fields such as `name`, `test_source_root`, `suffixes`, `unsupported`, adds or removes available features, and may call helper functions from the common test configuration.

## Dependencies

Python imports/helpers: `os`, `lit.llvm`, `lit.llvm.subst`. It depends on lit-provided `config`, `default_config`, and compiler-rt substitution helpers supplied by parent configuration.

## Integration Points

The file is consumed by LLVM lit before individual tests run, so changes affect discovery, feature availability, substitutions, and environment for all tests under its directory. It integrates this subset with parent compiler-rt test configuration and target-specific sanitizer runtime builds.

## Risks

Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization.

## Test and Build Signals

The primary signal is successful CMake/lit configuration evaluation for this file's directory.

## Source Notes

Top-level source cues were used for the purpose statement; no outside files were needed for this report.
