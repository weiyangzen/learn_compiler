# Research: sources/linux/arch/x86/kernel/pcspeaker.c

## Purpose
This file is a tiny platform-registration shim for the legacy PC speaker device on x86.

## Important APIs/Data Structures
It exposes one initcall, `add_pcspkr()`, which creates a `platform_device` named `"pcspkr"` using `platform_device_register_simple()`.

## Control Flow
At `device_initcall` time, `add_pcspkr()` registers the device and returns `PTR_ERR_OR_ZERO()` so probe failure is reflected as an initcall error code.

## Dependencies
It depends only on the platform device core and on some other driver in the tree binding to the `"pcspkr"` device name.

## Integration Points
This file does not implement the speaker itself; it merely causes the real driver to autoprobes on x86 systems that still want the legacy speaker endpoint.

## Risks
The file is intentionally minimal. The main risk is environmental: on systems that do not want or cannot expose the speaker, registration may be pointless but is still harmless.

## Test/Build Signals
The observable signal is whether a `pcspkr` platform device appears and binds to a driver during boot.
