# Research: sources/linux/tools/bootconfig/scripts/ftrace2bconf.sh

## Purpose
This script dumps the current ftrace/tracefs configuration as bootconfig key-value lines. It helps translate a live tracing setup into boot-time tracing configuration.

## Important APIs/Data Structures
Important helpers include `emit_kv`, `global_options`, `kprobe_event_options`, `synth_event_options`, `per_event_options`, `event_options`, `is_default_trace_option`, and `instance_options`. State variables such as `PREFIX`, `INSTANCE`, `DEFINED_VARS`, `UNRESOLVED_EVENTS`, and `GROUP_ENABLED` guide output.

## Control Flow
The script parses `--debug`, locates tracefs/debugfs tracing, emits global kernel options, dumps root instance options, then iterates through trace instances. Event dumping handles dynamic kprobes and synthetic events, group/all-event enablement, per-event triggers, filters, and histogram variable dependencies. Unresolved histogram-variable references are retried a few times before reporting an error.

## Dependencies
It depends on tracefs files, `/proc/mounts`, shell utilities, and libtracefs-compatible text interfaces exposed by the kernel. It reads live kernel tracing state and does not require the bootconfig parser.

## Integration Points
Its output is intended for `bootconfig` files consumed by `bconf2ftrace.sh` or appended to initrd images with `tools/bootconfig/main.c`. It uses bootconfig key namespaces such as `kernel.*`, `ftrace.*`, and `ftrace.instance.*`.

## Risks
Some tracefs state cannot round-trip cleanly. The script warns that wildcard-expanded function graph filters and ftrace filters are not supported because original wildcard expressions are lost. Return kprobes are skipped. Shell parsing of trigger and filter text is format-sensitive.

## Test/Build Signals
A useful signal is piping output to a file, applying it with `bconf2ftrace.sh --apply` on a test system, and comparing resulting tracefs state. Dry-run inspection should show expected keys for options, clocks, buffer sizes, events, filters, and triggers.
