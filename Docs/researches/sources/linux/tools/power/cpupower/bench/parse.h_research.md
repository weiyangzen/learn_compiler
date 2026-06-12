# Research: sources/linux/tools/power/cpupower/bench/parse.h

## Purpose

`parse.h` declares the cpufreq-bench configuration structure and parser/output helper APIs.

## Important APIs and Data Structures

`struct config` stores sleep/load durations and steps, cycle/round counts, CPU, governor, scheduler priority enum, verbosity, output stream, and optional output filename. It declares `string_to_prio()`, `prepare_output()`, `prepare_config()`, and `prepare_default_config()`.

## Control Flow

The header has no executable flow; it defines the shared data contract used by parser, main, benchmark, and system preparation modules.

## Dependencies

It requires `FILE` to be declared by including code and is coupled to the priority names understood by `parse.c` and `system.c`.

## Integration Points

All cpufreq-bench modules include or indirectly rely on this header to share benchmark configuration.

## Risks

The fixed `governor[15]` field can truncate longer governor names. The `output_filename` comment describes ownership, but current implementation primarily manages `FILE *` rather than this field.

## Test and Build Signals

Signals include all bench modules compiling against the same struct layout and command/config changes reflected in benchmark behavior.
