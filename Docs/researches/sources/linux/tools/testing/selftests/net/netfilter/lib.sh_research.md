# Research: sources/linux/tools/testing/selftests/net/netfilter/lib.sh

## Purpose
`netfilter/lib.sh` is a small wrapper library for netfilter selftests. It locates and sources the parent networking `lib.sh`, then adds a local `checktool()` helper.

## Important APIs/Data Structures
It defines `net_netfilter_dir` from `BASH_SOURCE[0]`, sources `$net_netfilter_dir/../lib.sh`, and defines `checktool <command> <message>`.

## Control Flow
When sourced, it immediately loads the parent library. `checktool()` executes its first argument, suppresses output, and exits with `ksft_skip` after printing a `SKIP` message if the command fails.

## Dependencies
It depends on Bash, `readlink -e`, the parent `../lib.sh`, and `ksft_skip` from that parent library.

## Integration Points
Most netfilter shell tests source this file for namespace helpers and consistent tool-skip handling.

## Risks
`checktool()` evaluates the command string through shell word splitting, so callers must pass simple trusted command strings. Because it exits directly on failure, it is only suitable during setup.

## Test/Build Signals
No standalone test output is produced. Consumers print `SKIP: Could not ...` and exit with the kselftest skip code when a required tool is missing.
