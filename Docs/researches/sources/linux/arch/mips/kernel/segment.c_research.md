# Research: sources/linux/arch/mips/kernel/segment.c

## Purpose
This file exposes MIPS segment-configuration register state through debugfs, turning CP0 segment control fields into a readable table.

## Important APIs/data structures
- `build_segment_config(char *str, unsigned int cfg)`: formatter for one segment-config halfword.
- `segments_show(struct seq_file *m, void *v)`: emits the table for all segments.
- `segments_info()`: debugfs registration hook.
- `DEFINE_SHOW_ATTRIBUTE(segments)`: seq-file boilerplate wrapper.

## Control flow
At device-init time, `segments_info()` checks `cpu_has_segments` and creates `debugfs` file `mips/segments`. Reading that file calls `segments_show()`, which reads `segctl0/1/2`, formats each segment’s access mode, physical mapping, caching bits, and exception behavior via `build_segment_config()`, and prints a fixed table covering segments 0 through 5.

## Dependencies
The file depends on debugfs, seq-file support, CPU feature flags, and CP0 segment-control register accessors. It also depends on `mips_debugfs_dir` being created earlier by `setup.c`.

## Integration points
It integrates with the MIPS debugfs hierarchy as a diagnostics aid. The output is purely observational and meant for developers inspecting runtime CPU segment mappings.

## Risks
The functional risk is low because the file is read-only diagnostics. The main concern is drift between printed semantics and the actual bit definitions in CP0 segment registers.

## Test/build signals
Build success depends on segment-register definitions and debugfs support. Runtime signals are presence of `/sys/kernel/debug/mips/segments` on capable CPUs and sensible decoded output for all six segments.
