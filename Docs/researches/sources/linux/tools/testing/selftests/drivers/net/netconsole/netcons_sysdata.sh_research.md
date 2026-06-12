# Research: sources/linux/tools/testing/selftests/drivers/net/netconsole/netcons_sysdata.sh

## Purpose
This test verifies runtime netconsole sysdata fields, including CPU number, task name, kernel release, and message ID, and confirms they disappear when disabled.

## Important APIs/Data Structures
Local setters toggle configfs files under `${NETCONS_PATH}/userdata/`: `cpu_nr_enabled`, `taskname_enabled`, `release_enabled`, and `msgid_enabled`. Validators inspect captured output for `cpu=`, `taskname=`, `release=`, and `msgid=` fields. `runtest` sends messages pinned to a selected CPU with `taskset`.

## Control Flow
The script loads modules, checks dependencies and `taskset`, configures a dynamic target, then runs three cases. Test 1 enables sysdata and validates fields. Test 2 adds user data while sysdata remains enabled and validates both behavior paths. Test 3 disables all sysdata fields and validates those fields are absent.

## Dependencies
It depends on `lib_netcons.sh`, configfs sysdata controls, netdevsim, netconsole, taskset, socat, namespaces, and access to `/dev/kmsg`.

## Integration Points
The test exercises netconsole userdata/sysdata configfs controls and runtime message formatting for kernel log output.

## Risks
It selects random CPUs, so systems with unusual CPU affinity constraints can affect `taskset`. Grep validations assume stable field names and line formatting.

## Test/Build Signals
Signals are captured files containing expected message text and sysdata fields when enabled, release matching `uname -r`, and absence of all sysdata fields after disabling.
