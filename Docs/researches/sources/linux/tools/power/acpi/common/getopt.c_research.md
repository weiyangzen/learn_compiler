# Research: sources/linux/tools/power/acpi/common/getopt.c

## Purpose

`getopt.c` is ACPICA's portable option parser for tools that need consistent handling across host environments.

## Important APIs and Data Structures

The public APIs are `acpi_getopt()` and `acpi_getopt_argument()`. Global state mirrors traditional getopt behavior through `acpi_gbl_opterr`, `acpi_gbl_optind`, `acpi_gbl_sub_opt_char`, and `acpi_gbl_optarg`; `current_char_ptr` tracks clustered short options.

## Control Flow

`acpi_getopt()` advances through `argv`, validates the option against the option descriptor string, handles required arguments (`:`), optional arguments (`+`), optional suboptions (`^`), required suboptions (`|`), and no-argument flags, then returns either the option character, `?`, or `ACPI_OPT_END`. `acpi_getopt_argument()` is a follow-up helper for two-character option arguments.

## Dependencies

It depends on ACPICA app headers and libc string/stdio behavior.

## Integration Points

ACPI utilities such as `acpidump` use this parser instead of libc `getopt()` to preserve ACPICA option syntax and globals.

## Risks

The parser is stateful and not reentrant. Optional argument behavior consumes the next argv entry, which can surprise callers if command grammars are not designed around it.

## Test and Build Signals

Signals include tools parsing clustered flags, required arguments, optional `-v` suboptions, `--` termination, illegal options, and missing-argument errors consistently.
