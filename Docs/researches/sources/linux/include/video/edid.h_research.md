# Research: sources/linux/include/video/edid.h

## Purpose
This internal kernel wrapper exposes EDID definitions to video code by including the UAPI EDID header.

## Important APIs/Data Structures
The file defines no new API of its own. Its exported content is whatever `<uapi/video/edid.h>` provides.

## Control Flow
There is no runtime flow. Including this header forwards compilation to the UAPI EDID declarations.

## Dependencies
It depends directly on `<uapi/video/edid.h>`.

## Integration Points
It integrates with kernel video/framebuffer code that includes the internal video path while sharing EDID definitions with UAPI.

## Risks
As a wrapper, its main risk is include-path churn. Removing it can break internal users that expect `<video/edid.h>`.

## Test/Build Signals
Build signals include successful compilation of video drivers including `<video/edid.h>`; runtime EDID parsing behavior is provided by consumers of the underlying UAPI definitions.
