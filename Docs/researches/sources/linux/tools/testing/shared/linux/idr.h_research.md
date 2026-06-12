# Research: sources/linux/tools/testing/shared/linux/idr.h

## Purpose
Forwards IDR API includes to the real kernel header for userspace shared tests.

## Important APIs/Data Structures
Includes `../../../../include/linux/idr.h`.

## Control Flow
The shim resolves `<linux/idr.h>` from userspace test include paths and delegates definitions to the kernel header.

## Dependencies
Depends on other shared shims satisfying transitive IDR header requirements.

## Integration Points
Allows data-structure tests to use kernel IDR interfaces directly.

## Risks
Transitive kernel dependencies can outgrow the shim environment.

## Test/Build Signals
Build success of IDR consumers is the validation signal.
