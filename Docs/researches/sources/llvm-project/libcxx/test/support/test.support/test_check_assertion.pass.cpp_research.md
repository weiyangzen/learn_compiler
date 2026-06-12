# Research: sources/llvm-project/libcxx/test/support/test.support/test_check_assertion.pass.cpp

## Purpose
Self-tests the libc++ assertion death-test support in `check_assertion.h`.

## Important APIs/Data Structures
Uses `DeathTest`, `DeathTestResult`, `Outcome`, `DeathCause`, `Matcher`, `MakeAnyMatcher`, `MakeAssertionMessageMatcher`, and public macros such as `EXPECT_ANY_DEATH`, `EXPECT_DEATH`, `EXPECT_DEATH_MATCHES`, `EXPECT_STD_ABORT`, `EXPECT_STD_TERMINATE`, and `TEST_LIBCPP_ASSERT_FAILURE`.

## Control Flow
`TestDeathTest` runs a child death test, compares the observed outcome and death cause to expected values, and prints diagnostic details on mismatch. `main` first checks raw death-test implementation outcomes, then checks the public macros on successful death cases.

## Dependencies
Requires Unix headers, hardening mode other than none, and no missing verbose-abort availability. Includes `<cassert>`, `<cstdio>`, `<string>`, and `check_assertion.h`.

## Integration Points
Protects the assertion-testing infrastructure used by many libc++ hardening and precondition tests.

## Risks
Behavior varies by `_LIBCPP_ASSERTION_SEMANTIC`; quick-enforce ignores message matching, observe semantics do not terminate, and enforce semantics use verbose aborts.

## Test/Build Signals
Runtime assertion success confirms expected termination causes, message matching, and macro behavior. Lit XFAIL handles platforms without verbose abort availability.
