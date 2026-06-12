# Research: sources/linux/arch/um/drivers/mconsole_kern.h

## Purpose
Kernel-side registration API for management-console devices.

## Important APIs/data structures
Defines `struct mconsole_entry` for deferred requests and `struct mc_device` for configurable device families. Also provides the `CONFIG_CHUNK` helper macro and the conditional `mconsole_register_dev` declaration or stub.

## Control flow
Device families fill a static `mc_device` and register it during init. `mconsole_kern.c` later looks these entries up by name to handle `config` and `remove` commands.

## Dependencies
Depends on `mconsole.h` and list primitives.

## Integration points
Shared by `line.h`, `mconsole_kern.c`, `stdio_console.c`, `ssl.c`, `ubd_kern.c`, and `vector_kern.c`.

## Risks
The callback signatures and naming convention are part of the runtime control plane; incompatible changes would break mconsole device discovery.

## Test/build signals
Signals are successful registration of device families and correct config-string formatting through `CONFIG_CHUNK`.
