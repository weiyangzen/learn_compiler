# Research: sources/linux/drivers/staging/media/atomisp/pci/input_system_public.h

## Purpose
This wrapper header exposes the public input-system API for the ISP2400 family.

## Important APIs/Data Structures
It directly includes `isp2400_input_system_public.h` and defines no additional symbols of its own.

## Control Flow
There is no local flow. Public users include this header to obtain the platform input-system API.

## Dependencies
Its dependency is `isp2400_input_system_public.h`.

## Integration Points
Stream and input setup code can include this stable wrapper rather than a platform-specific filename.

## Risks
The wrapper currently only includes ISP2400 public declarations, unlike the global/private wrappers that include both 2400 and 2401 variants. That asymmetry can surprise maintainers when adding ISP2401 public APIs.

## Test/Build Signals
Build validates the downstream public header. Runtime signals are indirect through input-system setup APIs declared there.
