# Research: sources/linux/drivers/staging/media/atomisp/pci/input_system_private.h

## Purpose
This wrapper header exposes private input-system declarations for both ISP2401 and ISP2400 implementations.

## Important APIs/Data Structures
It has no direct declarations; it includes `isp2401_input_system_private.h` and `isp2400_input_system_private.h`.

## Control Flow
There is no execution. Consumers include this file to access platform-private routines and types without selecting a platform header manually.

## Dependencies
The only dependencies are the two platform-private input-system headers.

## Integration Points
Input-system implementation files use this as a common include point for private platform operations.

## Risks
The wrapper can introduce name conflicts if both platform-private headers define common symbols without guards. It also makes it easy for generic code to depend on platform-private details.

## Test/Build Signals
Build validates that both platform private headers can be included together. Runtime signals are indirect through platform input-system behavior.
