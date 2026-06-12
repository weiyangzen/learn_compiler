# Research: sources/linux/tools/memory-model/scripts/runlitmus.sh

## Purpose
`runlitmus.sh` executes one litmus test through LKMM herd tooling, or translates a C litmus test to a hardware litmus test before running herd when `--hw` is selected. It writes the raw verification output to the appropriate `.litmus.out` file.

## Important APIs/Data Structures
Inputs are the litmus pathname, `LKMM_DESTDIR`, `LKMM_HERD_OPTIONS`, `LKMM_TIMEOUT_CMD`, and optional `LKMM_HW_MAP_FILE`. It uses `hwfnseg.sh` to build hardware-specific output names and preserves the source directory layout below the destination directory.

## Control Flow
It first verifies that the input is readable. If no hardware map is requested, or the LKMM output does not already exist, it writes a `Herd options:` header and runs `/usr/bin/time $LKMM_TIMEOUT_CMD herd7 $herdoptions $litmus` into `$LKMM_DESTDIR/$litmus.out`. In hardware mode it then creates a temporary theme with `gen_theme7`, rejects tests that fail `scripts/simpletest.sh`, translates the C litmus with `jingle7`, copies translation errors on zero generated tests, and finally runs `herd7 -unroll 0` on the generated hardware litmus file.

## Dependencies
Dependencies include POSIX shell utilities, `/usr/bin/time`, `herd7`, `gen_theme7`, `jingle7`, `Linux.call`, `Linux2${LKMM_HW_MAP_FILE}.map`, optional `$LKMM_HW_CAT_FILE`, timeout support, and the common argument environment. It assumes invocation from `tools/memory-model`.

## Integration Points
`checklitmus.sh` and `runlitmushist.sh` call this script as the execution primitive. The output file naming convention is consumed by `judgelitmus.sh`, `cmplitmushist.sh`, and history scripts.

## Risks
The script is sensitive to toolchain availability and to output naming consistency. Hardware mode intentionally ignores complex synchronization tests, so coverage differs from plain LKMM mode. Several destination paths are unquoted, so unusual litmus pathnames or destination directories can break command execution.

## Test/Build Signals
Successful execution creates a `.litmus.out` or hardware-suffixed `.out` file. The strongest smoke test is one known small litmus run followed by `judgelitmus.sh` on the same source.
