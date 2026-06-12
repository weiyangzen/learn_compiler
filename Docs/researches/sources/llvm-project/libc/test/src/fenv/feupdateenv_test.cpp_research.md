# Research: sources/llvm-project/libc/test/src/fenv/feupdateenv_test.cpp

## Purpose
Tests that feupdateenv restores an environment while preserving currently raised exception flags.

## Important APIs/Data Structures
Uses feupdateenv, fenv_t, FPUtil get_env, set_except, test_except, disable_except, and clear_except.

## Control Flow
The test disables traps, clears flags, saves the environment, sets FE_INVALID and FE_INEXACT, calls feupdateenv with the saved env, and verifies those flags are still raised.

## Dependencies
Depends on FPUtil FEnvImpl, FEnvSafeTest, UnitTest, and fenv_t.

## Integration Points
Registered as feupdateenv_test in libc_fenv_unittests to cover the environment-update operation distinct from plain fesetenv.

## Risks
Only one two-flag combination is tested, so other exception interactions rely on separate fenv tests.

## Test/Build Signals
Runtime signal is feupdateenv returning zero and FE_INVALID|FE_INEXACT remaining observable.
