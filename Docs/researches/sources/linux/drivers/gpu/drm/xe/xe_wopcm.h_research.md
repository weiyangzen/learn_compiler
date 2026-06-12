# Research: sources/linux/drivers/gpu/drm/xe/xe_wopcm.h

## Purpose
Declares the public WOPCM interface for the Xe driver. It is the narrow include surface used by other Xe initialization code to size and initialize Write Once Protected Content Memory.

## Important APIs/Data Structures
The header includes `xe_wopcm_types.h`, forward declares `struct xe_device`, and exports `xe_wopcm_init(struct xe_wopcm *wopcm)` plus `xe_wopcm_size(struct xe_device *xe)`.

## Control Flow
There is no executable control flow in this header. Including code calls `xe_wopcm_size()` for platform sizing and `xe_wopcm_init()` when a `struct xe_wopcm` embedded in GT microcontroller state is ready to be populated.

## Dependencies
The header depends on the type definition in `xe_wopcm_types.h`. It intentionally avoids including full Xe device definitions by using a forward declaration.

## Integration Points
This is the integration contract between Xe GT/device setup and the WOPCM implementation. Consumers do not need the internal register programming helpers from `xe_wopcm.c`.

## Risks
The API assumes the caller passes the embedded WOPCM object associated with a valid GT, because the implementation derives the GT and device with `container_of()`. Passing a detached object would corrupt that ownership assumption.

## Test/Build Signals
Compile failures here usually indicate missing `u32` or `struct xe_wopcm` visibility from the type header. Runtime behavior is tested through `xe_wopcm_init()` rather than this declaration file.
