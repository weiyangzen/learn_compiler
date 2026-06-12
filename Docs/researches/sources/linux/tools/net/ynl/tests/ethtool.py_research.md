# Research: sources/linux/tools/net/ynl/tests/ethtool.py

## Purpose

`ethtool.py` is a Python YNL-based ethtool-like utility used by tests to exercise Python bindings and common ethtool get/set operations.

## Important APIs and Data Structures

Important functions are `args_to_req()`, `print_field()`, `print_speed()`, `do_set()`, `do_get()`, `bits_to_dict()`, and `main()`. It uses `YnlFamily`, `schema_dir()`, and `spec_dir()` from the local Python YNL modules. Requests are Python dictionaries matching YNL JSON attribute names.

## Control Flow

`main()` parses ethtool-like flags, builds a `YnlFamily` from `ethtool.yaml` and `genetlink-legacy.yaml`, then dispatches to set or show operations. Set commands build a header with `dev-name`, parse attribute/value pairs, and call `ynl.do()`. Show commands call `do_get()`, optionally print raw JSON, or format fields, bitsets, speed modes, timestamps, features, channels, rings, statistics, and default device settings.

## Dependencies

The utility depends on Python standard modules, local `cli` and `lib` modules, ethtool YAML specs, schema files, and kernel ethtool netlink support.

## Integration Points

`test_ynl_ethtool.sh` invokes this script in a network namespace against netdevsim and veth devices. `tests/Makefile` installs it as a test file and rewrites wrapper paths for installed use.

## Risks

Some commands are TODO or only partially implemented, including bitmask parsing for set features/private flags. `--show-ring` appears to call `channels-get`, which is a behavior worth checking if ring output regresses. Output checks in shell tests are broad.

## Test and Build Signals

Signals include successful imports, successful `YnlFamily` creation, passing show/set shell test cases, and formatted output containing expected ethtool terms.
