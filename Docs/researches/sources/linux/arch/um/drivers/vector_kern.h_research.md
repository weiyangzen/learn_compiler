# Research: sources/linux/arch/um/drivers/vector_kern.h

## Purpose
Internal data-structure header for the UML vector network driver.

## Important APIs/data structures
Defines queue and device-private structures: `struct vector_queue`, `struct vector_estats`, and `struct vector_private`, plus option flags such as `VECTOR_RX`, `VECTOR_TX`, `VECTOR_BPF`, and header-verification return codes.

## Control flow
The structures here are filled by `vector_kern.c` and consumed by both `vector_kern.c` and `vector_transports.c` callbacks for header formation and verification.

## Dependencies
Depends on netdevice, skbuff, workqueue, interrupt, and `vector_user.h` types.

## Integration points
This header is the shared state contract for the vector core and transport-specific encapsulation layer.

## Risks
Because `struct vector_private` holds nearly all driver runtime state, field changes ripple through queue setup, transport builders, RX/TX paths, and ethtool statistics.

## Test/build signals
Clean compilation across the vector sources and correct runtime queue/stat behavior are the key signals.
