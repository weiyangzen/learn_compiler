# Research: sources/linux/scripts/dtc/dt_to_config

## Purpose
`dt_to_config` maps compatible strings from device tree inputs to likely driver source files and Kconfig symbols. It is a heuristic aid for building kernel config fragments for a board or device tree.

## Important APIs/Data Structures
Global hashes cache driver-to-config, compatible-to-driver, existing config values, hard-coded driver mappings, and whitelist entries. Important functions include `print_flags()`, `print_node()`, `scan_makefile()`, `find_kconfig()`, `handle_compatible()`, `read_dts()`, `read_config_file()`, and `cmd_line_err()`.

## Control Flow
The script parses options, optionally prints version/help/list data, validates include/exclude flag patterns, loads an existing config, seeds hard-coded mappings, verifies `scripts/dtc/dtx_diff`, then processes each device tree. `read_dts()` decompiles normalized DTS through `dtx_diff`, tracks node nesting, extracts `compatible` and `status`, and delegates each node to `handle_compatible()`. Driver discovery uses `git grep`; config discovery scans nearby Makefiles or Kbuild files.

## Dependencies
It is Perl using `Getopt::Long`, external `scripts/dtc/dtx_diff`, `git grep`, readable Makefiles/Kbuild files, and optional kernel `.config`. It must be run from a Linux kernel tree root.

## Integration Points
The script consumes DTS, DTB, or `/proc/device-tree` style inputs through `dtx_diff`, then links devicetree compatible strings to kernel drivers and Kconfig settings. `--config-format` emits commented fragment-style output.

## Risks
The script explicitly warns that results are heuristic. Driver matching by quoted compatible strings can produce false positives and miss macro-generated or header-only matches. Makefile scanning cannot model all Kbuild constructs. The script uses global state heavily, so caches and white/black lists affect later nodes.

## Test/Build Signals
Signals are report lines with flag strings, node paths, compatible values, driver paths, config expressions, and current config values. Tests should cover known compatibles, hard-coded mappings, missing drivers, multiple drivers/configs, `--include-suspect`, `--config-format`, and unavailable `dtx_diff`.
