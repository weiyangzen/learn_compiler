# Research: sources/linux/tools/testing/selftests/mount/run_nosymfollow.sh

## Purpose
`run_nosymfollow.sh` is the kselftest wrapper that executes the compiled `nosymfollow-test` binary.

## Important APIs/Data Structures
- Contains a single command: `./nosymfollow-test`.
- Uses the script shebang and SPDX header only.

## Control Flow
- Runs the sibling binary and inherits its exit status.

## Dependencies
- Requires `nosymfollow-test` to be built and executable in the current directory.
- Environment requirements are enforced by the binary, not the wrapper.

## Integration Points
- Registered as a `TEST_PROGS` entry by the mount Makefile.

## Risks
- No explicit skip logic; disabled namespace or mount support results in binary failure rather than wrapper-level skip.
- Assumes current working directory is the mount selftest output directory.

## Test/Build Signals
- Pass/fail status is exactly the wrapped binary's exit status.
