# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/devlink.sh

## Purpose
This script is a broad devlink conformance test for `netdevsim`. It validates firmware flash options, device parameters, regions and snapshots, reload semantics, namespace moves, resources, device info, health reporters, port resources, and port function rate objects.

## Important APIs/data structures
Important constants include `BUS_ADDR=10`, `PORT_COUNT=4`, `VF_COUNT=4`, `DEV_NAME`, `DEBUGFS_DIR`, and `DL_HANDLE`. Local helper APIs include `param_get`, `param_set`, `check_value`, `check_region_size`, `res_val_get`, `info_get`, health reporter checks, and rate object helpers such as `rate_attr_tx_rate_check`.

## Control flow
`setup_prepare` loads `netdevsim` and creates a four-port simulated device. `tests_run` executes `ALL_TESTS`. Tests drive `devlink dev flash`, `devlink dev param`, `devlink region`, `devlink dev reload`, `devlink resource`, `devlink health`, SR-IOV creation, eswitch switchdev mode, and rate node add/delete. Cleanup deletes the simulated device and unloads the module.

## Dependencies
It sources forwarding `lib.sh` for `tests_run`, `check_err`, `check_fail`, `cmd_jq`, and cleanup helpers. It requires `devlink`, `ip`, `jq`, `/sys/bus/netdevsim`, and debugfs controls exported by netdevsim.

## Integration points
The script integrates netdevsim debugfs knobs with userspace devlink ABI observations. It also uses network namespaces to verify reload and resource behavior after moving a devlink instance.

## Risks
Several tests depend on CLI feature availability and skip only specific parts. Timing around netns cleanup uses `devlink_wait`. Rate tests mutate SR-IOV and eswitch state, so cleanup ordering matters.

## Test/build signals
Each test sets `RET` and logs through `log_test`; the final exit status is `EXIT_STATUS`. Skips are emitted for missing dummy firmware, missing devlink parameter default support, or missing resource scope support.
