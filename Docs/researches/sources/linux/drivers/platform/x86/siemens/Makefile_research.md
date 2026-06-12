# Research: sources/linux/drivers/platform/x86/siemens/Makefile

## Purpose
The Makefile maps Siemens SIMATIC IPC Kconfig symbols to the corresponding object files. It is the build integration point for the class driver and CMOS battery monitoring modules.

## Important APIs/Data Structures
There are no runtime APIs. The important build mappings are `simatic-ipc.o`, `simatic-ipc-batt.o`, `simatic-ipc-batt-apollolake.o`, `simatic-ipc-batt-elkhartlake.o`, and `simatic-ipc-batt-f7188x.o`.

## Control Flow
Kbuild includes each object when its `CONFIG_SIEMENS_*` symbol evaluates to built-in or module. Module names follow the object basenames.

## Dependencies
Dependencies are declared in Kconfig; this file only consumes the resulting symbols.

## Integration Points
The object names match the platform-driver aliases and platform-device names used throughout the Siemens SIMATIC IPC stack. Frontend battery modules call exported symbols from `simatic-ipc-batt.o`.

## Risks
Changing object basenames would alter module names and platform aliases. Missing a Kconfig/object mapping would make a selectable symbol produce no driver.

## Test/Build Signals
Build validation is straightforward: each enabled `CONFIG_SIEMENS_*` symbol should compile or link its matching object, either built-in or as a module.
