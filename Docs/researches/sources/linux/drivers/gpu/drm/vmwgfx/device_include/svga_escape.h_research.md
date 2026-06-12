# Research: sources/linux/drivers/gpu/drm/vmwgfx/device_include/svga_escape.h

## Purpose
This header defines vendor-specific SVGA escape command identifiers for VMware hints, currently including fullscreen monitor-position hints.

## Important APIs/data structures
- `SVGA_ESCAPE_NSID_VMWARE` and `SVGA_ESCAPE_NSID_DEVEL` identify escape namespaces.
- `SVGA_ESCAPE_VMWARE_MAJOR_MASK`, `SVGA_ESCAPE_VMWARE_HINT`, and `SVGA_ESCAPE_VMWARE_HINT_FULLSCREEN` define VMware hint command IDs.
- `SVGAEscapeHintFullscreen` is the packed payload for fullscreen state and monitor position.

## Control flow
There is no runtime control flow in the header. Callers wrap these payloads inside SVGA FIFO escape commands and submit them to the device.

## Dependencies
The struct uses `uint32` and `int32` aliases, so it depends on an include chain that has already provided `vm_basic_types.h` or equivalent definitions.

## Integration points
The escape IDs integrate with generic SVGA FIFO escape command handling from `svga_reg.h`. vmwgfx display or hint paths can use the fullscreen hint payload to notify the host.

## Risks
The header is not self-contained for integer typedefs. Escape command IDs are vendor ABI constants; changing them breaks host interpretation. Packed layout is required for FIFO payload compatibility.

## Test/build signals
Build signals are successful compilation in files that include the required basic type definitions. Runtime signals are host acceptance of fullscreen hint escape commands and correct monitor-position interpretation.
