# Research: sources/linux/tools/testing/selftests/net/bridge_stp_mode.sh

## Purpose
This script tests bridge `stp_mode` netlink behavior. It verifies default auto mode, user/kernel/auto selection, rejection of mode changes while STP is active, idempotent active changes, namespace user-mode behavior, atomic mode+state setting, and persistence across disable/enable cycles.

## Important APIs/Data Structures
It uses `ALL_TESTS`, `RET`, `EXIT_STATUS`, `setup_ns`, `defer`, `defer_scopes_cleanup`, `check_err`, `check_fail`, and `log_test` from `lib.sh`. `bridge_info_get()` reads `ip -d -j link show` bridge `linkinfo.info_data` fields with `jq`.

## Control Flow
The script first checks `ip link add type bridge help` for `stp_mode`. Setup creates namespace `NS1`. Each test creates a bridge, sets it up, applies bridge type options (`stp_mode`, `stp_state`), then reads JSON bridge info to assert expected `stp_mode` or `stp_state`. Cleanup uses deferred commands and namespace deletion.

## Dependencies
It requires root, `iproute2` with bridge `stp_mode` support, `jq`, bridge kernel support, and sourced selftest helpers.

## Integration Points
The top-level net Makefile runs it as a shell test. It targets the bridge netlink interface and STP mode selection logic.

## Risks
Exact JSON field names and string values (`auto`, `user`, `kernel`) must remain stable. Running with old iproute2 correctly skips.

## Test/Build Signals
Each case logs a named test on success. Final `EXIT_STATUS` zero means all STP mode scenarios matched expectations.
