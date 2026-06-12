# Research: sources/llvm-project/libcxx/test/libcxx/assertions/modes/override_with_extensive_mode.pass.cpp

## Purpose
This test verifies per-translation-unit override of libc++ hardening mode to extensive mode.

## Important APIs/Data Structures
It uses `<cassert>`, `check_assertion.h`, and the compile flag `-U_LIBCPP_HARDENING_MODE -D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_EXTENSIVE`.

## Control Flow
`main` triggers a checked assertion and validates behavior consistent with extensive hardening. In debug-mode baselines, the test may compare assertion messages when verbose abort is available.

## Dependencies
Lit requires Unix headers, excludes C++03 and no-localization, expects failures for HWASAN and some verbose-abort-missing debug configurations.

## Integration Points
It checks libc++ hardening configuration override plumbing for extensive mode.

## Risks
Sanitizers may alter trap/abort behavior. Mode override must happen early enough in header configuration to affect assertion macros.

## Test/Build Signals
Passing means the translation unit uses extensive hardening despite any default mode.
