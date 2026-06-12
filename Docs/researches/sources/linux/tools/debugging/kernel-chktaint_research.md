# Research: sources/linux/tools/debugging/kernel-chktaint

## Purpose
`kernel-chktaint` decodes the kernel taint bitmask from `/proc/sys/kernel/tainted` or a user-provided value and prints human-readable explanations.

## Important APIs/Data Structures
The shell script defines `usage()` and `addout()`, stores accumulated output in `out`, and checks individual taint bits with shell arithmetic. It also reports tainted loadable modules from sysfs when possible.

## Control Flow
The script parses options, reads the taint value, prints the raw value, tests each known taint bit, appends explanatory text for set and unset states, prints the accumulated report, then scans module taint metadata to list affected modules.

## Dependencies
It depends on `/bin/sh`, `/proc/sys/kernel/tainted`, module metadata under `/sys/module`, standard shell utilities, and kernel taint bit definitions encoded in the script.

## Integration Points
It is installed by `tools/debugging/Makefile` and provides a user-friendly diagnostic wrapper for kernel support/debug workflows.

## Risks
Kernel taint bits can evolve, requiring updates to keep explanations current. Systems without procfs/sysfs access will have reduced functionality. Shell portability matters because it uses `/bin/sh`.

## Test/Build Signals
No compilation is required. Runtime validation includes running without arguments on a live system, with explicit numeric taint values, and checking usage output for invalid options.
