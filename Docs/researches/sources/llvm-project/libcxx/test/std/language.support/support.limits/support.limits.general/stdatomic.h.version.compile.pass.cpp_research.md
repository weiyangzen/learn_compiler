# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/stdatomic.h.version.compile.pass.cpp

## Purpose
This generated support-limits test validates the feature-test macro exposed by the C compatibility header `<stdatomic.h>`. It checks when libc++ advertises standard atomic support through that header.

## Important APIs and data structures
The only macro under test is `__cpp_lib_stdatomic_h`, expected to have value `202011L` in C++23 and later. It represents the C++ library's `<stdatomic.h>` support.

## Control flow
The file includes `<stdatomic.h>` and `test_macros.h`, then branches on `TEST_STD_VER`. Modes before C++23 reject the macro. C++23 and C++26-or-later require `__cpp_lib_stdatomic_h == 202011L`.

## Dependencies
The source is marked `// UNSUPPORTED: no-threads`, reflecting atomics/threading configuration requirements in the libc++ test suite. It depends on `<stdatomic.h>`, `test_macros.h`, and generated support-limits metadata.

## Integration points
This file connects C compatibility atomic header support with libc++ feature-test reporting and `<version>`. It is related to, but distinct from, the C++ `<atomic>` support-limits tests outside this work item.

## Risks
Atomic support can be configuration-sensitive. Advertising the macro in a no-thread or incomplete atomic configuration would mislead code that relies on `<stdatomic.h>`.

## Test/build signals
Lit skips the test for `no-threads`. In supported configurations, clean compilation confirms the macro appears only in C++23 and later with value `202011L`.
