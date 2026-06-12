# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_common.sh

## Purpose
This helper file provides common tc packet counter polling utilities for forwarding selftests. It standardizes exact, at-least, and any-hit checks over tc filter statistics.

## Important APIs/Data Structures
It sets `CHECK_TC="yes"` and defines `tc_check_packets`, `tc_check_at_least_x_packets`, and `tc_check_packets_hitting`. Each function delegates to `busywait` with `until_counter_is` and `tc_rule_handle_stats_get`.

## Control Flow
Callers pass a tc rule selector, handle, and expected count. The helper waits up to `TC_HIT_TIMEOUT` for the requested counter predicate, returning success or failure to the caller's `check_err`/`check_fail` logic.

## Dependencies
It assumes `busywait`, `until_counter_is`, `tc_rule_handle_stats_get`, and `TC_HIT_TIMEOUT` are provided by the broader `lib.sh` environment. It also requires `tc` command support through those helpers.

## Integration Points
This file is the counter assertion layer shared by many tc tests in this work item. It connects packet generation to tc rule hit validation without duplicating polling logic.

## Risks
Counter polling can produce false failures if packets arrive after the timeout or if stats are delayed by hardware offload. Exact-count checks are especially sensitive to background traffic or duplicate packets.

## Test/Build Signals
The helper returns shell status only; user-visible signals are emitted by callers. It has no standalone test or build result.
