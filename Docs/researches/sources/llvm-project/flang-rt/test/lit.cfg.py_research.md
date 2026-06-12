# Research: sources/llvm-project/flang-rt/test/lit.cfg.py

## Purpose
Main lit configuration for flang-rt regression tests. It defines shell behavior, file suffixes, compiler/tool substitutions, include and library substitutions, and optional CUDA feature exposure.

## Important APIs/data structures
Defines helper `shjoin`, sets `config.name`, `config.test_format`, `config.suffixes`, `config.test_source_root`, `config.test_exec_root`, and substitutions `%isysroot`, `%flang`, `%clang`, `%cc`, `%include`, and `%libdir`. It uses `llvm_config.use_default_substitutions`, `ToolSubst`, `FindTool`, and `llvm_config.with_environment`.

## Control flow
The file chooses lit's internal shell unless `LIT_USE_INTERNAL_SHELL` overrides it, registers many Fortran/C/IR suffixes as test files, imports default LLVM substitutions, configures roots, optionally adds macOS sysroot flags, binds compiler tools, extends `PATH` to LLVM tools, and marks `offload-cuda` available when configured.

## Dependencies
Depends on Python `shlex`, `lit.util`, `lit.llvm`, generated config variables for compiler paths, source/build directories, sysroot, and offload support.

## Integration points
All main flang-rt lit tests use this configuration for tool names and runtime library paths. `no-cpp-dep.c` relies directly on `%cc`, `%include`, and `%libdir`.

## Risks
Shell-mode changes can alter command semantics, especially tests using `&&`. Missing compiler tools are fatal by design. CUDA feature gating must match the runtime build.

## Test/build signals
`check-flang-rt` should discover supported suffixes, find LLVM tools such as FileCheck, and expose `offload-cuda` only for CUDA offload builds.
