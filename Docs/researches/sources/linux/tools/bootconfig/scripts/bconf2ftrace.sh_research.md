# Research: sources/linux/tools/bootconfig/scripts/bconf2ftrace.sh

## Purpose
This script converts a bootconfig file into ftrace/tracefs commands and can optionally apply them to the running system. It is a bridge from boot-time tracing bootconfig syntax to tracefs control files.

## Important APIs/Data Structures
The script imports `xbc.sh`, which exposes `xbc_init`, `xbc_has_key`, `xbc_get_val`, `xbc_has_branch`, and `xbc_subkeys`. Internal helpers include `set_value_of`, `set_array_of`, `setup_event`, `setup_events`, `setup_instance`, and histogram formatting helpers such as `print_one_histogram`.

## Control Flow
Argument parsing accepts `--debug`, `--apply`, `--init`, and a bootconfig file. If applying as non-root, it re-execs through `sudo`. It locates tracefs or debugfs tracing, optionally sources `ftrace.sh` and initializes ftrace, then parses the bootconfig into a temporary list. Global `kernel.*` keys are applied first, followed by root `ftrace` settings and each `ftrace.instance.*` branch. Without `--apply`, commands are printed rather than executed.

## Dependencies
It depends on `/proc/mounts`, tracefs/debugfs, shell utilities, `id`, `sudo`, and the `bootconfig` binary. Actual application requires root permissions and a kernel with relevant ftrace files and features.

## Integration Points
It consumes list output from `bootconfig -l` through `xbc.sh`. It writes to tracefs files such as `events/*/*/filter`, `events/*/*/trigger`, `kprobe_events`, `synthetic_events`, `trace_options`, `current_tracer`, and instance directories.

## Risks
The script uses `eval` in several paths, including command execution and size conversion, so malformed values can be hazardous when applying. Shell word splitting makes quoting important for filters and actions. Feature availability varies by kernel, so a valid bootconfig may fail on a tracefs instance that lacks specific files.

## Test/Build Signals
Dry-run output is the safest signal: it should print the expected tracefs commands. Applying with `--init --apply` on a test machine should create instances, events, filters, triggers, histograms, and options matching the bootconfig.
