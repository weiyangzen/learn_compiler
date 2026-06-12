# Research: sources/linux/tools/power/acpi/tools/acpidump/apmain.c

## Purpose

`apmain.c` is acpidump's entry point, command-line parser, action scheduler, and top-level dispatcher.

## Important APIs and Data Structures

Important local routines are `ap_display_usage()`, `ap_do_options()`, and `ap_insert_action()`. `action_table[AP_MAX_ACTIONS]` stores deferred table requests, and `_DECLARE_GLOBALS` causes `acpidump.h` globals to be defined here. `AP_SUPPORTED_OPTIONS` encodes the accepted ACPICA getopt options.

## Control Flow

Startup initializes ACPICA debug and OS layers, defaults output to stdout, parses options, inserts default dump-all action when none are supplied, then walks `action_table` and dispatches to all/name/address/file dump routines. It closes redirected output and optionally reports its final size.

## Dependencies

It depends on ACPICA initialization, `acpi_getopt()`, string-to-integer conversion, and the table/file APIs declared in `acpidump.h`.

## Integration Points

This file binds user-visible acpidump options to the Linux table backend and output modules.

## Risks

`ap_insert_action()` increments before checking the maximum, so the fixed action array boundary is a point to watch. Global option effects such as XSDT disabling influence later OS table discovery.

## Test and Build Signals

Signals include `acpidump -h`, `-v`, `-vd`, `-s`, `-b`, `-o`, `-a`, `-f`, `-n`, `-r`, `-c on/off`, and repeated `-x` options behaving as documented.
