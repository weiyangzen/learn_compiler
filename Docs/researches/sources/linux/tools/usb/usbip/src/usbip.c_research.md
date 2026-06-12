# Research: sources/linux/tools/usb/usbip/src/usbip.c

## Purpose

`usbip.c` is the main command dispatcher for the usbip client utility.

## Important APIs/Data Structures

`struct command` maps command names to handler functions and usage printers. Global options are `--debug`, `--log`, and `--tcp-port`.

## Control Flow

`main()` parses global options, finds the requested command in `cmds`, rewrites `argc/argv` for that command, and calls its handler. Built-in `help` and `version` handlers print aggregate or command-specific information.

## Dependencies

It depends on getopt, syslog, shared logging flags, network port setup, and command handlers declared in `usbip.h`.

## Integration Points

It is the front door for attach, detach, list, bind, unbind, and port subcommands.

## Risks

Unknown commands fall back to help and failure. Global option parsing stops before subcommand-specific parsing, so option order matters.

## Test/Build Signals

Build success creates the `usbip` binary. Runtime signals include correct help/version output and successful dispatch to each subcommand.
