# Research: sources/linux/tools/testing/selftests/drivers/net/netconsole/netcons_overflow.sh

## Purpose
This test verifies the maximum number of netconsole userdata entries and ensures attempts to exceed that limit fail.

## Important APIs/Data Structures
`MAX_USERDATA_ITEMS=256` mirrors the kernel netconsole limit. `create_userdata_max_entries` repeatedly sets `USERDATA_KEY` and calls `set_user_data`. `verify_entry_limit` attempts one extra configfs directory.

## Control Flow
After module and dependency setup, the script creates a network and dynamic target, creates 256 userdata entries, temporarily disables `set -e` to attempt the 257th entry, and fails the test if that extra `mkdir` succeeds.

## Dependencies
It depends on `lib_netcons.sh`, configfs userdata support, netconsole, netdevsim, and basic shell tools.

## Integration Points
The test directly probes netconsole configfs userdata limits through directory creation.

## Risks
The constant must stay synchronized with kernel implementation. Creating many configfs entries can leave clutter if cleanup fails.

## Test/Build Signals
Signals are successful creation of the maximum supported entries and failure of the additional entry creation, followed by `ksft_pass`.
