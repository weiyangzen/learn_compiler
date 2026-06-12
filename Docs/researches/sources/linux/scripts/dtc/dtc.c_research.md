# Research: sources/linux/scripts/dtc/dtc.c

## Purpose
`dtc.c` is the main command-line entry point for the device tree compiler. It selects input and output formats, parses options, loads a tree, runs checks and fixups, and emits DTS, DTB, assembly, YAML when enabled, or null output.

## Important APIs/Data Structures
Global options declared in `dtc.h` are defined here: `quiet`, `reservenum`, `minsize`, `padsize`, `alignsize`, `phandle_format`, `generate_symbols`, `generate_fixups`, `auto_label_aliases`, and `annotate`. Helpers include `is_power_of_2()`, `fill_fullpaths()`, `guess_type_by_name()`, and `guess_input_format()`.

## Control Flow
`main()` parses long/short options, validates mutually exclusive size options and annotation constraints, opens dependency output if requested, guesses formats when omitted, loads input with `dt_from_source()`, `dt_from_fs()`, or `dt_from_blob()`, fills full paths, enables plugin fixups, runs checks, generates labels/fixups/phandles, optionally sorts, opens output, and dispatches to the selected serializer.

## Dependencies
It depends on `dtc.h`, `srcpos.h`, `util_getopt_long()`, filesystem `stat`, libfdt magic constants, and the parser/reader/writer modules linked into `dtc`.

## Integration Points
Kernel DTB builds, `dtx_diff`, `dt_to_config`, and developer invocations call this binary. CLI options `-W` and `-E` connect to `checks.c`; `-@`, `-L`, and plugin input connect to overlay symbol/fixup generation.

## Risks
Format guessing can choose unintended input/output if file extensions are ambiguous or stdin/stdout are used. `-q` increments quietness twice in the shown code, which suppresses diagnostics faster than a single increment would. YAML output is compiled out when `NO_YAML` is defined by the Makefile.

## Test/Build Signals
Signals are valid converted output, dependency file creation, check warnings/errors, and exit status 2 for unforced invalid trees. Tests should cover all input formats, guessed formats, `-f`, `-s`, `-@`, `-L`, `-A`, `-T`, padding/alignment, and dependency generation.
