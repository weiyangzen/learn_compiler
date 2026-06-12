# Research: sources/linux/scripts/dtc/dtx_diff

## Purpose
`dtx_diff` normalizes device tree inputs to sorted DTS text and optionally diffs two normalized trees. Inputs can be DTS source, DTB/FDT blobs, or `/proc/device-tree`-style directories.

## Important APIs/Data Structures
The main helper is `compile_to_dts(dtx, dtc_include)`. Global option state includes `annotate`, `diff_flags`, `diff_color`, `dtc_sort`, `srctree`, `DTC`, and selected input file paths. It builds `cpp_flags` and a `DTC` command string that always emits DTS to stdout.

## Control Flow
The script parses display, source-tree, annotation, sorting, and diff options. It locates a preferred kernel-built `scripts/dtc/dtc`, falls back to `dtc` in `PATH`, constructs include flags, then either prints normalized DTS for one input or diffs process-substitution outputs for two inputs.

## Dependencies
It depends on Bash, `cpp`, `dtc`, `diff`, `hexdump`, `grep`, `git`, `which`, `dirname`, and kernel source include-prefix paths. It also depends on `ARCH` for architecture-specific include paths when preprocessing DTS source.

## Integration Points
`dt_to_config` uses this script to normalize device trees before parsing. Developers use it to compare DTB/DTS outputs independent of property ordering when `-s` sorting is enabled.

## Risks
The script builds command strings with unquoted paths in several places, so paths with spaces are fragile. Include path handling can be wrong for device trees from different architectures in a single diff, as documented in its usage text. Fallback to system `dtc` may differ from kernel-built `dtc`.

## Test/Build Signals
Signals are normalized DTS output, colored or full-context diffs when requested, and helpful preprocessing hints when include resolution fails. Tests should cover DTS, DTB magic detection, directory input, `-S`, `KBUILD_OUTPUT`, annotation levels, unsorted output, and missing `dtc`.
