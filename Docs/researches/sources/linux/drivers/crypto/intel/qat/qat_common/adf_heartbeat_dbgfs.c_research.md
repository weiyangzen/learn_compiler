# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_heartbeat_dbgfs.c

## Purpose
Implements debugfs controls and statistics for heartbeat status, timer configuration, sent/failed query counts, and optional synthetic fault injection.

## Important APIs/Data Structures
Exports `adf_heartbeat_dbgfs_add` and `adf_heartbeat_dbgfs_rm`; internal file ops back `status`, `queries_sent`, `queries_failed`, `config`, and optional `inject_error` files.

## Control Flow
Read paths format counters or map the liveness enum to `0`/`-1`. The config write path parses a new interval, clamps it to the minimum supported value, persists it in config, converts to ticks, sends the admin timer update, and updates in-memory state. The error-injection write path only accepts `1
` and delegates to `adf_heartbeat_inject_error`. Add/remove functions create and tear down the debugfs tree attached to `accel_dev->debugfs_dir`.

## Dependencies
Uses generic debugfs helpers, heartbeat core functions, admin timer programming, and config persistence helpers.

## Integration Points
Expected to be called from the broader debugfs setup/teardown path after `adf_heartbeat_init` has allocated state.

## Risks
User-triggered reconfiguration hits live firmware state, so invalid values or partial failures can leave persisted config and live programming out of sync. The narrow accepted write formats mitigate this somewhat.

## Test/Build Signals
Presence of the debugfs directory and correct live updates to timer/status provide the primary runtime signal. Build gating depends on debugfs and optional error injection config.
