# Research: sources/linux/include/linux/nitro_enclaves.h

## Purpose
Provides a tiny include wrapper for Nitro Enclaves kernel/UAPI definitions.

## Important APIs/Data Structures
This header primarily includes the UAPI Nitro Enclaves header; it does not define additional kernel-side structures or functions in this file.

## Control Flow
No local control flow exists. Consumers include this path to access Nitro Enclaves constants and ioctl-facing definitions from UAPI.

## Dependencies
Depends on `uapi/linux/nitro_enclaves.h`.

## Integration Points
Used by Nitro Enclaves driver or related code that wants kernel include-path access to the UAPI definitions.

## Risks
Kernel-only additions should not be confused with UAPI contract changes; this wrapper currently carries no independent behavior.

## Test/Build Signals
Compile coverage from Nitro Enclaves driver code is the main signal. UAPI compatibility tests belong to the underlying UAPI header and driver ioctl paths.
