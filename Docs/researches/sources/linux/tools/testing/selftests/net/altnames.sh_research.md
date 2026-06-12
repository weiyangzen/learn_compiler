# Research: sources/linux/tools/testing/selftests/net/altnames.sh

## Purpose
This shell selftest verifies network device alternative names. It adds short and long altnames to a dummy device, resolves the device by those names, checks JSON output, and confirms deletion removes name lookup.

## Important APIs/Data Structures
The script uses forwarding `lib.sh` test framework variables (`ALL_TESTS`, `NUM_NETIFS`, `RET`, `EXIT_STATUS`) and helpers (`check_err`, `check_fail`, `log_test`, `tests_run`, `pre_cleanup`). Local constants are `DUMMY_DEV`, `SHORT_NAME`, and `LONG_NAME`.

## Control Flow
`setup_prepare()` creates a dummy device. `altnames_test()` adds a short altname, reads `ip -j -p link show` JSON through `jq`, validates `altnames[0]`, verifies original-name lookup, adds a long altname, validates `altnames[1]`, deletes the short altname, and checks that showing by the deleted name fails. Cleanup deletes the dummy device.

## Dependencies
It depends on root privileges through the kselftest framework, `iproute2` altname support, `jq`, dummy netdevice support, and the sourced forwarding library.

## Integration Points
The top-level net Makefile lists this script in `TEST_PROGS`. It integrates with the common net selftest shell harness rather than standalone TAP output.

## Risks
The test assumes JSON altname ordering matches insertion order. Missing `jq` or old `ip` behavior causes setup or check failures.

## Test/Build Signals
Pass is a logged `altnames test` with final `EXIT_STATUS` zero. Failures identify add/delete errors, JSON parsing errors, or unexpected continued lookup by deleted altname.
