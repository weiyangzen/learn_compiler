# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/ethtool-coalesce.sh

## Purpose
This test validates ethtool coalescing get/set behavior on a netdevsim netdev, including numeric coalesce fields and adaptive RX/TX booleans.

## Important APIs/data structures
It sources `ethtool-common.sh` for netdevsim creation and the `check` result helper. Local associative arrays map ethtool set names to display names: `SETTINGS_MAP`, `CURRENT_SETTINGS`, and `EXPECTED_SETTINGS`.

## Control flow
The script skips if `ethtool -h` lacks coalesce support, creates a netdevsim device, reads initial values for all mapped fields, then sets each field to a random 32-bit value with `ethtool -C`. After each update it refreshes all displayed values with `ethtool -c` and compares the aggregate state to expected state. It finally toggles adaptive RX and TX and greps the display line.

## Dependencies
Dependencies are `ethtool`, `awk`, bash associative arrays, `netdevsim`, `udevadm`, sysfs, and the common helper. It requires root-level device creation.

## Integration points
It uses the traditional ethtool CLI text output rather than JSON for coalesce values, exercising netdevsim's ethtool ops through the userspace CLI.

## Risks
The test is sensitive to output spelling in `ethtool -c`, which is why field names are mapped explicitly. Random values may make failures less reproducible unless the failing value is captured externally.

## Test/build signals
The script prints `PASSED all N checks` or `FAILED X/Y checks` and exits `0` or `1`; old ethtool support exits `4`.
