# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_common.h

## Purpose
- Declares the shared Nitrox software-service APIs used across the PF driver, request path, and crypto front-ends.

## Important APIs/Data Structures
- Exposes crypto algorithm registration/unregistration, context allocation/free, device reference helpers, common software init/cleanup, packet-response tasklet entry, request submission, and backlog flushing.
- No concrete data structures are defined here; it is a shared declaration hub.

## Control Flow
- Header-only declaration file; actual control flow lives in `nitrox_algs.c`, `nitrox_lib.c`, ISR code, and request-manager code outside this subset.

## Dependencies
- Includes `nitrox_dev.h` and `nitrox_req.h`.

## Integration Points
- Included by AEAD, algorithm-registration, ISR, HAL-adjacent logic, and software resource management.
- Defines the public internal interface that binds the Nitrox crypto front-end to the lower request and device layers.

## Risks
- This file hides several important implementations outside the subset, so interface stability matters: any signature drift immediately affects many Nitrox components.
- Because it mixes lifecycle, crypto, and tasklet hooks, it is effectively a broad coupling point for the Nitrox driver.

## Test/Build Signals
- Build signal: many Nitrox sources depend on these declarations resolving.
- Runtime signal: successful device init, algorithm registration, request processing, and tasklet-driven completions all depend on the implementations behind these declarations.
