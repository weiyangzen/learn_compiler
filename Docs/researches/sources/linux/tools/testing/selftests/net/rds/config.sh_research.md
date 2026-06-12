# Research: sources/linux/tools/testing/selftests/net/rds/config.sh

## Purpose

`config.sh` prepares a kernel `.config` for running the RDS selftests, optionally enabling gcov instrumentation for RDS-only coverage reports.

## Important APIs/Data Structures

- `CONF_FILE` optionally selects a target config via `-c`.
- `GENERATE_GCOV_REPORT` is set by `-g`.
- `FLAGS` passes `--file <config>` to `scripts/config` when requested.
- The script toggles `CONFIG_MODULES`, `CONFIG_RDS`, `CONFIG_RDS_TCP`, gcov options, `CONFIG_NET_NS`, `CONFIG_VETH`, and `CONFIG_NET_SCH_NETEM`.

## Control Flow

The script parses `-g` and `-c`, builds `scripts/config` arguments, disables modules, enables RDS and RDS TCP, then either enables RDS-specific gcov or disables gcov-related settings. Finally it enables the namespace, veth, and netem features needed by the runtime test.

## Dependencies

It depends on being run from a kernel source tree with `scripts/config` available. The target config must be writable.

## Integration Points

`run.sh` later checks for exactly these config choices and skips if required settings are missing or `CONFIG_MODULES` is enabled. The gcov settings integrate with `run.sh` coverage collection under `/sys/kernel/debug/gcov`.

## Risks

The script uses `set -e -u -x`, so any config command failure aborts. It deliberately disables modules because the RDS test expects built-in support. Running it against the wrong config file can alter an unintended kernel configuration.

## Test/Build Signals

Successful execution leaves a config where `CONFIG_RDS`, `CONFIG_RDS_TCP`, `CONFIG_NET_NS`, `CONFIG_VETH`, and `CONFIG_NET_SCH_NETEM` are enabled and `CONFIG_MODULES` is disabled. With `-g`, RDS gcov is enabled while global gcov profiling is disabled.
