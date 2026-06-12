# Research: sources/llvm-project/compiler-rt/test/safestack/lit.cfg.py

## Purpose
This Python lit configuration file defines how the SafeStack tests are discovered, parameterized, filtered, and launched.

## Important APIs/Data Structures
Important configuration symbols include `name`, `name_suffix`, `test_source_root`, `suffixes`, `substitutions`, `clang`, `target_cflags`, `lto_supported`, `lto_flags`, `target_os`, `unsupported`, `sanitize`, and 1 more. The file mutates lit `config`/`lit_config` state rather than defining C APIs.

## Control Flow
Control flow is module-level lit setup: it assigns test formats and suffixes, adjusts substitutions/features, and conditionally excludes or marks tests based on target platform and configured runtime support.

## Dependencies
dependencies are expressed through the compiler-rt lit/CMake harness and platform libc/runtime availability.

## Integration Points
Integrates with LLVM lit by defining formats, suffixes, substitutions, feature gates, and environment needed by the SafeStack tests.

## Risks
the main risk is silent drift between harness configuration and the runtime/library behavior being asserted

## Test/Build Signals
Build/test signal is successful lit configuration import plus the resulting substitutions/features consumed by matching tests
