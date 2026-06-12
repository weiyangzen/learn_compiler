# Research: sources/linux/tools/testing/selftests/net/hsr/hsr_common.sh

## Purpose
Provides shared helpers for HSR and PRP selftests, mainly ping validation, IPv6 gating, prerequisite checks, and common result handling.

## Important APIs/data structures
Functions are `is_v6`, `do_ping`, `do_ping_long`, `stop_if_error`, and `check_prerequisites`. Shared variables include `ret`, `ksft_skip`, and caller-provided `ipv6`.

## Control flow
Callers source this file, then invoke `check_prerequisites` and topology-specific functions. `do_ping` skips IPv6 targets when `ipv6=false`; `do_ping_long` parses ping output and rejects loss or duplicates.

## Dependencies
The helper sources `../lib.sh` and depends on `ip netns exec`, `ping`, `sed`, `cut`, and caller-created namespaces.

## Integration points
`hsr_ping.sh`, `prp_ping.sh`, and `hsr_redbox.sh` use these helpers to standardize ping behavior and failure propagation.

## Risks
`do_ping_long` parses localized ping output after forcing `LANG=C`; output format changes can still break parsing. Callers must define namespace variables and `ipv6` before use.

## Test/build signals
Failures set `ret=1` and print `FAIL` messages. `check_prerequisites` exits with kselftest skip code when `ip` is unavailable.
