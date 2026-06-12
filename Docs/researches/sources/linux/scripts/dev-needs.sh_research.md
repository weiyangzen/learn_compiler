# Research: sources/linux/scripts/dev-needs.sh

## Purpose
`dev-needs.sh` runs on a booted target and reports the probe dependency chain for devices under `/sys/devices`. It can show dependencies as device paths, compatibles, drivers, modules, firmware-node paths, Graphviz edges, or `tsort` edges.

## Important APIs/Data Structures
Arrays `CONSUMERS` and `OUT_LIST` implement breadth-first traversal and output edges. Functions include `add_suppliers()`, `add_parent()`, `already_seen()`, `dev_to_detail()`, and detail renderers such as `detail_compat()`, `detail_driver()`, `detail_graphviz()`, and `detail_tsort()`.

## Control Flow
The script parses output-mode flags and filter options, seeds `CONSUMERS` from arguments, then iterates non-recursively. For each unseen consumer, it optionally follows `supplier:*` device links and parent devices, filters links without drivers unless requested, records edges, and finally sorts/uniqs detail output.

## Dependencies
It uses Bash-style arrays/functions despite a `/bin/sh` shebang, so it requires a shell with compatible features. Runtime dependencies include `realpath`, `ls`, `cat`, `basename`, `sort`, `uniq`, `cut`, and a mounted sysfs with device-link metadata.

## Integration Points
The script is a diagnostic for Linux device probing and fw_devlink-style supplier relationships. Its output can feed Graphviz or `tsort` to visualize or order dependencies.

## Risks
Because it needs live `/sys/devices`, results are target- and boot-state-dependent. The `/bin/sh` shebang is risky on systems where `sh` is not Bash-compatible. Device names and sysfs paths are mostly unquoted, so unusual spaces would break parsing. Sync-state-only links are intentionally skipped to avoid proxy cycles.

## Test/Build Signals
Signals include dependency lists ending near root devices, optional inclusion of no-driver dependencies, and valid edge output for `-g`/`-t`. Tests should run on a target with known suppliers and compare default, no-devlink, no-parent, and allow-no-driver behavior.
