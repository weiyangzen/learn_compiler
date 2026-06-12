# Research: sources/llvm-project/libcxx/test/support/check_assertion.h

## Purpose
Implements libc++ assertion and death-test support. It runs expressions in a child process, captures output, classifies how the child died, and checks assertion diagnostics for hardening-mode tests.

## Important APIs/data structures
`Matcher`, `MatchResult`, `MakeAssertionMessageMatcher`, and `MakeAnyMatcher` validate captured stderr. `DeathCause` classifies verbose abort, `std::abort`, `std::terminate`, trap, setup failures, and invalid deaths. `Outcome` and `DeathTestResult` carry verdicts. `DeathTest` owns fork, pipe, IO capture, wait, and reporting logic. Macros such as `EXPECT_DEATH`, `EXPECT_ANY_DEATH`, `EXPECT_STD_ABORT`, `EXPECT_STD_TERMINATE`, and `TEST_LIBCPP_ASSERT_FAILURE` expose test-facing assertions.

## Control flow
`DeathTest::Run` installs signal and terminate handlers, forks, redirects child stdout/stderr to pipes, runs the expression, exits with a sentinel if it did not die, then the parent captures IO and interprets `waitpid` status. Matcher failures are reported with child output.

## Dependencies
Requires C++11 and POSIX APIs: `fork`, `pipe`, `dup2`, `read`, `waitpid`, and signals. It also includes `test_macros.h` and `test_allocator.h`.

## Integration points
Overrides `std::__libcpp_verbose_abort` when building libc++ tests, adding marker-delimited diagnostics and controlled death causes.

## Risks
This header is POSIX-specific and mutates process-global signal and terminate handlers. Regex matching must track libc++ assertion message formatting. Child IO capture reads stdout before `waitpid`, so tests producing large output could deadlock if pipe buffers fill.

## Test/build signals
Build fails below C++11. Runtime failures print expected and actual death causes, assertion text, child exit code, stderr, and stdout.
