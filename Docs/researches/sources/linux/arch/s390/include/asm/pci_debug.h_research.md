# Research: sources/linux/arch/s390/include/asm/pci_debug.h

## Purpose
Provides lightweight debug-event wrappers for the s390 PCI subsystem.

## Important APIs/data structures
Exports debug-info handles `pci_debug_msg_id` and `pci_debug_err_id`, plus macros/functions `zpci_dbg`, `zpci_err`, `zpci_err_hex_level()`, and `zpci_err_hex()`.

## Control flow
Debug messages are routed either through formatted debug events or short text events. Hex dumps are emitted directly through `debug_event()`.

## Dependencies
Depends on the s390 debug feature interface in `asm/debug.h`.

## Integration points
Used throughout the zPCI implementation to emit debug and error information without open-coding the debug API.

## Risks
The `zpci_err` macro truncates into a 16-byte buffer by design, so callers cannot treat it as a general logging path. Otherwise the main risk is only debug verbosity or missing diagnostics.

## Test/build signals
Signals are mostly observational: debug traces should appear when enabled and not break normal operation. Compile-time use is straightforward.
