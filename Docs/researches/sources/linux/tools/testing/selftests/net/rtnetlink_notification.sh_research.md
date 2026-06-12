# Research: sources/linux/tools/testing/selftests/net/rtnetlink_notification.sh

## Purpose
`rtnetlink_notification.sh` checks rtnetlink multicast notification paths for multicast and anycast address changes. It creates and deletes a dummy interface while `ip monitor` listens, then verifies that expected address notification lines are emitted.

## Important APIs and Data Structures
`ALL_TESTS` contains `kci_test_mcast_addr_notification` and `kci_test_anycast_addr_notification`. Both tests use `tmpfile`, a background `ip monitor` process, `monitor_pid`, and `match_result`. The shared device name is `test_dev=test-dummy1`. Result handling comes from `lib.sh` helpers such as `check_err`, `log_test`, `defer`, `kill_process`, and `tests_run`.

## Control Flow
The script requires root and the `ip` command. Each test starts an `ip monitor` process, waits briefly, checks that the monitor process survived, creates and brings up the dummy device, deletes it, waits for notifications, and counts matching lines in the captured output. The multicast test expects four IPv4/IPv6 multicast notifications; the anycast test enables IPv6 forwarding on the dummy and expects two link-local anycast notifications.

## Dependencies
It depends on `lib.sh`, `ip`, `grep`, `mktemp`, `/proc`, IPv4/IPv6 address notification support, dummy interfaces, and the iproute2 monitor subcommands `maddr` and `acaddress`.

## Integration Points
The file is a kselftest shell test using the common selftests `lib.sh` runner. It validates kernel rtnetlink notification emission by observing iproute2 monitor output rather than using a custom netlink socket.

## Risks
The test is timing-sensitive because it uses `sleep 1` before and after device churn. Older iproute2 versions may not keep the monitor process alive for the requested channel and cause a skip. Any unrelated monitor output containing the dummy name and expected addresses could affect the grep count, although the unique device name limits this risk.

## Test/Build Signals
Successful runs log expected notification counts and exit with `EXIT_STATUS` from `tests_run`. Skip signals include non-root execution, missing `ip`, or an iproute2 monitor command too old to stay running. Failures appear as mismatched expected counts or dummy interface operation errors.
