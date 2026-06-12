# Research: sources/linux/fs/proc/cmdline.c

## Purpose
`cmdline.c` implements `/proc/cmdline`, exposing the saved kernel command line as a single newline-terminated proc file.

## Important APIs/Data Structures
The file defines `cmdline_proc_show()` and `proc_cmdline_init()`. It uses global `saved_command_line` and `saved_command_line_len`, plus proc helpers `proc_create_single()` and `pde_make_permanent()`.

## Control Flow
At `fs_initcall`, `proc_cmdline_init()` creates a single-show proc entry named `cmdline`, marks it permanent, and sets its reported size to the saved command-line length plus the trailing newline. A read invokes `cmdline_proc_show()`, which writes the command line and a newline to the seq file.

## Dependencies
The implementation depends on procfs, seq_file, initcall ordering, and boot command-line globals declared through proc internal headers.

## Integration Points
The file contributes one root-level proc entry and is unconditionally included by the proc Makefile. It is a common user-space ABI consumed by init systems, diagnostics, container tooling, and kernel-parameter inspection tools.

## Risks
The main risk is ABI stability: users expect `/proc/cmdline` to exist and contain exactly the saved command line plus newline. `proc_create_single()` failure is not checked before `pde_make_permanent(pde)`, so this code assumes root proc entry creation succeeds during init.

## Test/Build Signals
Build signals are normal procfs builds. Runtime signals include `/proc/cmdline` existing, matching the boot command line, having the expected reported size, and remaining present because the proc entry is permanent.
