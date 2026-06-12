# Research: sources/linux/tools/testing/selftests/drivers/net/dsa/test_bridge_fdb_stress.sh

## Purpose
stress-tests bridge FDB learning and deletion on a DSA setup by repeatedly creating many FDB entries through a forwarding topology.

## Important APIs/Data Structures
- Functions/classes: `cleanup`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs cleanup, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `ip`

## Integration Points
Integrates with the broader networking selftest hierarchy and the helper binaries or libraries listed in the local Makefile.

## Risks
DSA wrappers depend on a real DSA-capable topology and the generic forwarding tests being available at the expected relative path; failures may reflect hardware topology or forwarding config rather than wrapper logic. Additional local risks: timing waits may hide races or create flakes; cleanup traps must stay correct to avoid leaked namespaces/devices.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness.
