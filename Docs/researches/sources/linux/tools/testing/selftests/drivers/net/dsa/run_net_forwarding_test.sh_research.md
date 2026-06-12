# Research: sources/linux/tools/testing/selftests/drivers/net/dsa/run_net_forwarding_test.sh

## Purpose
wraps an arbitrary generic forwarding test name so it can run against DSA topology configuration.

## Important APIs/Data Structures
- This file is intentionally small; its main API surface is the script or Makefile entry point consumed by the kselftest harness.

## Control Flow
Loads `forwarding.config`, derives the generic forwarding test name from the wrapper filename, and sources that generic test with the original command-line arguments so DSA-specific interface variables are active during execution.

## Dependencies
- `source "$libdir"/forwarding.config`
- `source "./$testname" "$@"`

## Integration Points
Integrates DSA hardware/topology configuration with the generic `tools/testing/selftests/net/forwarding` test suite by sourcing the common test after configuration is loaded.

## Risks
DSA wrappers depend on a real DSA-capable topology and the generic forwarding tests being available at the expected relative path; failures may reflect hardware topology or forwarding config rather than wrapper logic.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness.
