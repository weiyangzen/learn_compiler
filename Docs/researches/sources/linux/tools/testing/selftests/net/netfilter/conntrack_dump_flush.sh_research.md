# Research: sources/linux/tools/testing/selftests/net/netfilter/conntrack_dump_flush.sh

## Purpose
This wrapper runs the `conntrack_dump_flush` helper in an isolated network namespace.

## Important APIs/Data Structures
The entire script is `exec unshare -n ./conntrack_dump_flush`, so it delegates all test logic to the generated C binary.

## Control Flow
The shell process replaces itself with `unshare -n`, which starts the helper in a new network namespace.

## Dependencies
It requires `unshare`, root or sufficient namespace capabilities, and a built `./conntrack_dump_flush` executable.

## Integration Points
It connects the Makefile-generated helper to the kselftest `TEST_PROGS` shell entrypoint.

## Risks
Any failure to create a namespace or locate the helper prevents the real test from running. Diagnostics come from `unshare` or the C helper.

## Test/Build Signals
Exit status is exactly the helper's exit status after namespace creation succeeds.
