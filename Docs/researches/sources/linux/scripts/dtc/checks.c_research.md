# Research: sources/linux/scripts/dtc/checks.c

## Purpose
`checks.c` implements validation and fixup passes for the in-memory device tree compiler model. It checks structural correctness, naming rules, phandles, bus-specific address formats, interrupts, graph bindings, and selected style rules before output generation.

## Important APIs/Data Structures
`struct check` contains a name, callback, data pointer, warning/error flags, status, and prerequisite list. Macros `WARNING`, `ERROR`, `CHECK`, and `CHECK_ENTRY` define checks. Public entry points are `parse_checks_option()` and `process_checks()`. The `check_table[]` array is the ordered registry.

## Control Flow
`process_checks()` iterates enabled checks and calls `run_check()`. `run_check()` recursively runs prerequisites, traverses all nodes with `check_nodes_props()`, sets pass/fail state, and reports fatal errors unless output is forced. Some checks mutate the tree, notably phandle/path reference fixups, removal of redundant `name` properties, and omission of unused nodes.

## Dependencies
It depends on `dtc.h` tree/data APIs, `srcpos.h` diagnostics, libfdt byte-order helpers, and global options such as `quiet`, `generate_symbols`, and DTS plugin flags. It assumes `fullpath`, `basenamelen`, and parent links were populated before checks run.

## Integration Points
`dtc.c` calls `process_checks()` after parsing/loading and before label/fixup generation and serialization. CLI `-W` and `-E` are routed to `parse_checks_option()`, allowing warnings and errors to be enabled or disabled by check name.

## Risks
Checks can have side effects, so ordering and prerequisites matter. Plugin handling intentionally tolerates unresolved external references in some paths. The validation set is heuristic for bindings such as PCI, I2C, SPI, GPIO, interrupts, and graph endpoints, and can warn on unusual but intentional trees.

## Test/Build Signals
Signals are named warnings/errors with source positions, exit status 2 on unforced errors, and successful forced output with warnings when `-f` is used. Tests should cover duplicate names, invalid phandles, references, bus-specific `reg` formats, interrupts, graph endpoints, and `-Wno-*`/`-E*` option behavior.
