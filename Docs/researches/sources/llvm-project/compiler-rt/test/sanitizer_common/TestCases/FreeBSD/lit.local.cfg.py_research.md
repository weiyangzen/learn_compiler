# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/FreeBSD/lit.local.cfg.py

## Purpose
This Python lit configuration file defines how the sanitizer_common tests for FreeBSD are discovered, parameterized, filtered, and launched.

## Important APIs/Data Structures
Important configuration symbols include `parent`, `unsupported`, `root`. The file mutates lit `config`/`lit_config` state rather than defining C APIs.

## Control Flow
Control flow is module-level lit setup: it assigns test formats and suffixes, adjusts substitutions/features, and conditionally excludes or marks tests based on target platform and configured runtime support.

## Dependencies
dependencies are expressed through the compiler-rt lit/CMake harness and platform libc/runtime availability.

## Integration Points
Integrates with LLVM lit by defining formats, suffixes, substitutions, feature gates, and environment needed by the sanitizer_common tests.

## Risks
the main risk is silent drift between harness configuration and the runtime/library behavior being asserted FreeBSD-specific headers or syscalls limit portability

## Test/Build Signals
Build/test signal is successful lit configuration import plus the resulting substitutions/features consumed by matching tests
