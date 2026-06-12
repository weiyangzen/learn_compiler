# Research: sources/linux/tools/testing/selftests/net/packetdrill/ksft_runner.sh

## Purpose
This wrapper runs one packetdrill script under kselftest/KTAP for the requested IP version matrix.

## Important APIs/Data Structures
The `ip_args` associative array maps `ipv4`, `ipv4-mapped-ipv6`, and `ipv6` to packetdrill command-line options, local/gateway/remote addresses, Fast Open cookies, and CMSG constants. It also uses `optargs` and a configurable `failfunc` for slow machines.

## Control Flow
The script validates that exactly one packetdrill script was supplied, skips all tests if `packetdrill` is absent, derives supported `--ip_version` values from the script header or defaults to all three variants, prints a KTAP plan, then runs each variant inside `unshare -n`.

## Dependencies
It depends on Bash associative arrays, `packetdrill`, `unshare`, `grep`, `cut`, and kselftest `ktap_helpers.sh`.

## Integration Points
Packetdrill `.pkt` tests can constrain their IP family with a `--ip_version=` line; this runner turns that into kselftest subtests and standardizes addresses and macro definitions.

## Risks
The parser accepts only a single `ipv4` or `ipv6` header override; multiple or unsupported values fail the wrapper. Slow machines turn failures into expected failures with relaxed tolerance.

## Test/Build Signals
Output is KTAP: one planned subtest per IP version, pass on zero packetdrill exit status, skip-all when packetdrill is not in PATH, and xfail behavior when `KSFT_MACHINE_SLOW` is set.
