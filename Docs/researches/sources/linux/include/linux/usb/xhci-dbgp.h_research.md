# Research: sources/linux/include/linux/usb/xhci-dbgp.h

## Purpose
Declares early xHCI debug capability console hooks. It supports early boot parsing, hardware setup, and console registration for xDBC when the relevant early console support is configured.

## Important APIs/Data Structures
Exports `early_xdbc_parse_parameter`, `early_xdbc_setup_hardware`, and `early_xdbc_register_console` under the enabled configuration. Disabled stubs return success or no-op for setup and registration.

## Control Flow
Early boot code parses an xDBC parameter, attempts to initialize xHCI debug hardware before the normal USB stack is available, and registers an early console for diagnostic output. Later boot code can transition to normal console handling.

## Dependencies
Uses `__init` annotations from the kernel init infrastructure. It depends on xHCI debug capability implementation and early console support outside this header.

## Integration Points
Integrated by architecture or driver early-console paths that need USB3 debug output during boot and crash investigation before regular drivers are initialized.

## Risks
Early boot code has limited allocator, locking, and device-model support. The disabled stubs can hide missing debug support if callers do not check configuration. Hardware setup must not conflict with later xHCI driver ownership.

## Test/Build Signals
Build signals are configurations with xDBC early console support. Runtime signals include command-line parsing, early console output over xDBC, graceful no-op behavior when disabled, and handoff to normal USB/xHCI drivers.
