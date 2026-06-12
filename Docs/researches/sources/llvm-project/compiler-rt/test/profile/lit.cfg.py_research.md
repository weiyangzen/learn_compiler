# Research: sources/llvm-project/compiler-rt/test/profile/lit.cfg.py

## Purpose
This Python lit configuration file defines how the profile runtime instrumentation tests are discovered, parameterized, filtered, and launched.

## Important APIs/Data Structures
Important configuration symbols include `fatal`, `name`, `target_arch`, `test_source_root`, `profile_lit_binary_dir`, `test_exec_root`, `target_triple`, `target_os`, `suffixes`, `excludes`, `cxx_mode_flags`, `lto_supported`, and 30 more. The file mutates lit `config`/`lit_config` state rather than defining C APIs.

## Control Flow
Control flow is module-level lit setup: it assigns test formats and suffixes, adjusts substitutions/features, and conditionally excludes or marks tests based on target platform and configured runtime support.

## Dependencies
dependencies are expressed through the compiler-rt lit/CMake harness and platform libc/runtime availability.

## Integration Points
Integrates with LLVM lit by defining formats, suffixes, substitutions, feature gates, and environment needed by the profile runtime instrumentation tests.

## Risks
process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive raw profile layout, value profiling counts, and llvm-profdata formatting changes can break expectations

## Test/Build Signals
Build/test signal is successful lit configuration import plus the resulting substitutions/features consumed by matching tests
