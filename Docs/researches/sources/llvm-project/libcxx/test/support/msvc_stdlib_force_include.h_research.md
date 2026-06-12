# Research: sources/llvm-project/libcxx/test/support/msvc_stdlib_force_include.h

## Purpose
Configures the libc++ test suite when it is run against the MSVC standard library instead of libc++.

## Important APIs/Data Structures
The header defines CRT and STL compatibility macros, feature-test shims for the MSVC frontend, `TEST_STD_VER`, `TEST_SHORT_WCHAR`, and `TEST_ABI_MICROSOFT`. It also creates an `AssertionDialogAvoider` object outside DevCRT mode.

## Control Flow
Preprocessor branches silence CRT warnings, prevent Windows `min`/`max` macros, configure assertion reporting, simulate `__has_feature` and `__has_attribute`, then derive `TEST_STD_VER` from MSVC `_HAS_CXX*` macros.

## Dependencies
Includes `<crtdbg.h>`, `<stdlib.h>`, and `<version>`. It errors if `_LIBCPP_VERSION` is defined.

## Integration Points
Used as a force-include file in MSVC STL test configurations so shared libc++ tests can compile under that environment.

## Risks
Macro ordering is critical because force-includes affect every translation unit. Incorrect use when targeting libc++ is explicitly rejected.

## Test/Build Signals
Successful MSVC STL test configuration depends on this header; incorrect feature simulation manifests as broad compile failures.
