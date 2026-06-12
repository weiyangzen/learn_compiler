# Research: sources/linux/include/uapi/video/edid.h

## Purpose
This small UAPI header preserves the old include path for EDID users by including the canonical UAPI EDID definitions.

## Important APIs/Data Structures
The file does not define its own structs or constants. Its API surface is the transitive inclusion of `<linux/types.h>` and the UAPI EDID data definitions available through the kernel video include path.

## Control Flow
There is no runtime control flow. Compilation flow is include-only: a user including this path receives the EDID UAPI declarations.

## Dependencies
It depends on the canonical EDID UAPI header present in the include tree.

## Integration Points
It integrates with framebuffer/video userspace code that historically included `<video/edid.h>` or equivalent exported paths.

## Risks
Removing or changing this wrapper can break source compatibility for old userspace. Because it is a pass-through header, duplicated definitions must be avoided.

## Test/Build Signals
Build signal is successful compilation of userspace or kernel code including the wrapper. Runtime signals are not applicable beyond consumers parsing EDID through the canonical definitions.
