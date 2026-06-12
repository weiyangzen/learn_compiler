# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-ci.h

## Purpose
`ddbridge-ci.h` is the public local header for Digital Devices bridge CI support. It exposes attach and detach functions used by the ddbridge core while keeping CI implementation details in `ddbridge-ci.c`.

## Important APIs/Data Structures
- Include guard `__DDBRIDGE_CI_H__` protects the header.
- It includes `ddbridge.h` so `struct ddb_port` and related types are visible.
- Declared APIs are `ddb_ci_attach(struct ddb_port *port, u32 bitrate)` and `ddb_ci_detach(struct ddb_port *port)`.

## Control Flow
The header contains no runtime flow. It defines the compile-time contract that callers use to attach a CI implementation to a port and later release it.

## Dependencies
The header depends on `ddbridge.h` and fixed-width type `u32` from the kernel headers included through ddbridge. It assumes the implementation is linked into the composite ddbridge object by the local Makefile.

## Integration Points
ddbridge core code includes this header to call CI setup/teardown for CI-capable port types. `ddbridge-ci.c` provides the implementation, while Kconfig/Makefile decide whether the declarations are compiled into a build.

## Risks
The API is minimal and gives callers no type-level indication of supported port types; unsupported hardware is reported at runtime by `ddb_ci_attach()`. Callers must provide a valid initialized `ddb_port` and must pair successful attach with detach to release EN50221 and optional module resources.

## Test/Build Signals
Build validation is successful inclusion from ddbridge core objects and resolution of `ddb_ci_attach`/`ddb_ci_detach` at link time. Runtime validation is covered by CI attach/detach tests in `ddbridge-ci.c`.
