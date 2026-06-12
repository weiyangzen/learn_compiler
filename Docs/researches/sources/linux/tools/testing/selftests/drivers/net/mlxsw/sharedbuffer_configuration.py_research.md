# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/sharedbuffer_configuration.py

## Purpose
This Python selftest mutates and verifies mlxsw devlink shared-buffer configuration. It checks that pools, TC bindings, and port-pool thresholds can be changed and restored without unintended side effects.

## Important APIs/Data Structures
`RandomValuePicker` generates valid random replacement values, while `RecordValuePicker` stores original values for restoration. `CommonItem` and `CommonList` provide `var_tuple`, `weak_eq`, and lookup helpers. Domain objects include `Pool`, `TcBind`, `PortPool`, and `Port`.

## Control Flow
The script locates a devlink device, enumerates ports, pools, TC binds, and port pools through JSON devlink commands, then applies check routines. Each routine saves current state, sets one object, reads state again, verifies only the intended variable fields changed, logs the result, and later restores saved values.

## Dependencies
It depends on Python `subprocess`, `json`, `random`, the `devlink` command, and device support for `devlink sb pool`, `tc bind`, and `port pool` operations.

## Integration Points
The script is a standalone kselftest-style executable. It integrates with devlink JSON output as its data model and writes test status lines compatible with selftest logs.

## Risks
Random values can expose edge cases but also make failures harder to reproduce. Some pools and multicast TCs are skipped because they cannot be changed. The code assumes devlink JSON schema stability.

## Test/Build Signals
Signals are `[ OK ]` or `[FAIL]` log lines for each object verification. Failures indicate incorrect value programming or unintended changes to other shared-buffer objects.
