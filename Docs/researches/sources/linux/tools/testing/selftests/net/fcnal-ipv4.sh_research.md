# Research: sources/linux/tools/testing/selftests/net/fcnal-ipv4.sh

## Purpose
This is a two-line dispatcher for the shared functional networking test harness. It runs only the IPv4 test set from `fcnal-test.sh`.

## Important APIs and Data Structures
The only command is `./fcnal-test.sh -t ipv4`. The `-t ipv4` argument is interpreted by `fcnal-test.sh` as the predefined IPv4 group containing ping, TCP, UDP, bind, runtime, and netfilter tests.

## Control Flow
The shell executes `fcnal-test.sh` in the current working directory and passes through its exit status. All setup, cleanup, logging, namespace creation, and assertions live in the target script.

## Dependencies
This wrapper depends on `/bin/sh` and an executable `fcnal-test.sh` adjacent to it. The transitive runtime dependencies are those of `fcnal-test.sh`.

## Integration Points
The wrapper provides a kselftest-friendly entry point for running just IPv4 functional coverage without invoking IPv6 or miscellaneous use-case tests.

## Risks
Because it uses a relative path, it assumes the test is launched from the directory containing `fcnal-test.sh`. It has no local error handling or skip logic.

## Test and Build Signals
The wrapper itself has no build step. Its only signal is the exit status and output of `fcnal-test.sh -t ipv4`.
