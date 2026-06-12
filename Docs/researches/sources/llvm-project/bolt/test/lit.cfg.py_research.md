# Research: sources/llvm-project/bolt/test/lit.cfg.py

## Purpose
This is the top-level lit configuration for the BOLT test suite. It defines test formats, suffixes, features, tool substitutions, runtime-library arguments, and target-derived feature names.

## Important APIs and Data Structures
Important APIs are lit's `config`, `lit.formats.ShTest`, `llvm_config`, `ToolSubst`, `FindTool`, and the local `calculate_arch_features()` helper. It registers tools such as `llvm-bolt`, `perf2bolt`, `llvm-bolt-binary-analysis`, `link_fdata`, and `process-debug-line`.

## Control Flow
Lit loads this file, chooses internal or external shell mode based on `LIT_USE_INTERNAL_SHELL`, sets source/execution roots, adds features like `bolt-runtime`, configures clang/ld.lld, appends substitutions, and registers LLVM/BOLT tools for RUN lines.

## Dependencies
It depends on LLVM lit infrastructure, configured BOLT CMake variables such as `bolt_obj_root`, `bolt_clang`, runtime library paths, target lists, and LLVM tool directories.

## Integration Points
This file is the central integration layer between BOLT tests and the build tree. Every listed test file relies on substitutions and features declared here.

## Risks
Misconfigured substitutions can break the entire suite. Tool argument injection for runtime libraries must stay synchronized with BOLT runtime build options.

## Test/Build Signals
Signals include lit discovering BOLT tests, resolving all required tools as fatal substitutions, setting target features like `aarch64-registered-target`, and respecting per-test timeout support.
