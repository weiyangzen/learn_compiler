# Research: sources/linux/tools/power/acpi/tools/acpidbg/acpidbg.c

## Purpose

`acpidbg.c` is a userspace terminal bridge to the kernel ACPI AML debugger debugfs file, supporting both interactive and one-command batch modes.

## Important APIs and Data Structures

Key constants include `ACPI_AML_FILE`, buffer sizes, mode/state values, and prompt markers. Static state consists of command/log circular buffers, `struct circ_buf` descriptors, batch command pointers, mode flags, prompt tracking, and the selected debugfs path. Main helpers include `acpi_aml_read()`, `acpi_aml_write()`, batch read/write variants, `acpi_aml_loop()`, `acpi_aml_readable()`, and `acpi_aml_flush()`.

## Control Flow

`main()` parses `-b`, `-f`, and `-h`, opens the debugfs file nonblocking, sets stdin/stdout nonblocking, optionally drains stale output, and enters a `select()` loop. The loop moves bytes between stdin, stdout, and the kernel debugger file while batch mode watches for debugger prompts to know when to stop.

## Dependencies

It depends on ACPICA prompt constants, Linux `circ_buf.h`, POSIX `open()`, `fcntl()`, `select()`, nonblocking I/O, and debugfs path `/sys/kernel/debug/acpi/acpidbg`.

## Integration Points

The tool exposes the kernel AML debugger as a normal userspace command, useful for ACPI debugging workflows without writing custom debugfs clients.

## Risks

The circular buffer size must remain a power of two for `CIRC_*` macros. Prompt parsing is heuristic and can terminate batch mode incorrectly if debugger output resembles a prompt. The tool requires debugfs and appropriate privileges.

## Test and Build Signals

Signals include clean compilation, `acpidbg -h` output, interactive command echo/log flow through debugfs, and batch mode returning after one prompt without hanging.
