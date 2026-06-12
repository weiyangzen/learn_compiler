# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_nbio.h

## Purpose
`ras_nbio.h` defines the generic NBIO RAS abstraction for interrupt handling and memory partition mode discovery.

## Important APIs/Data Structures
`struct ras_nbio_ip_func` contains callbacks for controller interrupt handling, ATHUB error-event interrupt handling, and `get_memory_partition_mode`. `struct ras_nbio` stores IP version, versioned ops, and platform system callbacks. Public declarations cover hw init/fini and IRQ error handling.

## Control Flow
The header has no runtime flow. It defines the callback surface used by `ras_nbio.c` and version-specific NBIO implementations.

## Dependencies
It includes `ras.h` and forward-declares `ras_core_context`.

## Integration Points
`ras_nbio.c` implements the generic layer, `ras_nbio_v7_9.c` supplies the concrete ops table, and `ras_core.c` uses NBIO for RAS IRQ handling and current NPS mode.

## Risks
The NPS mode callback is optional at the type level, but UMC initialization requires a valid nonzero mode. A versioned implementation that omits it will cause later failures.

## Test/Build Signals
Build should verify callback signatures. Tests can mock a `ras_nbio_ip_func` to verify generic dispatch and NPS-mode error handling.
