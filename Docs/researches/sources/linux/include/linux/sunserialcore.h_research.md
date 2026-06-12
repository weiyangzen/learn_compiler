# Research: sources/linux/include/linux/sunserialcore.h

## Purpose
Declares shared Sun serial, keyboard, mouse, and console helper interfaces for SPARC/Sun UART drivers.

## Important APIs/data structures
Keyboard constants `SUNKBD_RESET`, `SUNKBD_L1`, `SUNKBD_UP`, and `SUNKBD_A` support L1-A handling. APIs include mouse baud detection helpers, UART minor registration/unregistration, console device-tree matching, and console termios setup.

## Control flow
Sun serial drivers register UART minors, detect mouse baud from incoming bytes, match consoles against device-tree nodes, derive termios defaults, and unregister minors during teardown.

## Dependencies
Depends on device model, serial core, console support, and device-tree nodes supplied by includers.

## Integration points
Used by Sun/SPARC serial drivers and console paths that support Sun keyboard and mouse conventions.

## Risks
Minor allocation and console matching must agree with firmware/device-tree ordering. Keyboard byte constants are hardware protocol details.

## Test/build signals
SPARC/Sun serial builds, console selection tests, keyboard L1-A handling, mouse baud detection, and UART unregister paths are useful signals.
