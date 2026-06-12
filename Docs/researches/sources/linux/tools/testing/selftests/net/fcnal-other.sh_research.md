# Research: sources/linux/tools/testing/selftests/net/fcnal-other.sh

## Purpose
This wrapper runs the miscellaneous use-case group from the shared functional networking harness.

## Important APIs and Data Structures
The script contains `./fcnal-test.sh -t other`. The target harness expands `other` to the `use_cases` group, including bridge/VRF interactions, IPv6 link-local ping with multiple interfaces, and SNAT on VRF.

## Control Flow
The wrapper immediately execs the shared harness command in a normal shell sense and returns its exit status. All test orchestration happens in `fcnal-test.sh`.

## Dependencies
It depends on `/bin/sh` and adjacent `fcnal-test.sh`. Transitive dependencies include the commands and kernel features required by the `use_cases` section of the harness.

## Integration Points
This file provides a separate kselftest shard for functional scenarios that are not part of the pure IPv4 or IPv6 groups.

## Risks
It assumes the current directory contains `fcnal-test.sh`. The wrapper has no independent skip logic and cannot distinguish setup failure from assertion failure.

## Test and Build Signals
The only signal is the exit code and output from `fcnal-test.sh -t other`.
