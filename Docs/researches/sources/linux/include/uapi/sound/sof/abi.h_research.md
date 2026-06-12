# Research: sources/linux/include/uapi/sound/sof/abi.h

## Purpose
This header defines Sound Open Firmware ABI version encoding and compatibility helpers shared by SOF firmware, topology data, and kernel/client parsers.

## Important APIs/Data Structures
It exposes `SOF_ABI_MAJOR`, `SOF_ABI_MINOR`, `SOF_ABI_PATCH`, `SOF_ABI_VER()`, extraction macros for major/minor/patch, `SOF_ABI_VERSION_INCOMPATIBLE()`, `SOF_ABI_VERSION`, `SOF_ABI_MAGIC`, and `SOF_IPC4_ABI_MAGIC`.

## Control Flow
Clients encode a 32-bit ABI version, compare major versions for incompatibility, and use magic values to distinguish IPC3 and IPC4 ABI payloads.

## Dependencies
It includes `<linux/types.h>` but otherwise consists of constants and macros.

## Integration Points
It integrates with SOF topology manifests, binary data headers, firmware loaders, and tools that validate ABI compatibility before parsing payloads.

## Risks
The compatibility macro only checks major version; consumers must still handle minor/patch feature availability. Changing magic or version packing would break stored firmware/topology assets.

## Test/Build Signals
Build signals are SOF UAPI include compilation. Runtime signals include successful topology/firmware ABI validation and expected rejection of incompatible major versions.
