# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_util.h

## Purpose
Declares common vcodec utility data types, logging macros, debug variables, and helper prototypes used by decoder and encoder code.

## Important APIs/Data Structures
`struct mtk_vcodec_mem` stores CPU VA, DMA address, and size; `struct mtk_vcodec_fb` stores framebuffer DMA metadata. Logging macros are `mtk_v4l2_err`, `mtk_vcodec_err`, `mtk_v4l2_debug`, and `mtk_vcodec_debug`. Prototypes cover register lookup, VDEC sys writes, DMA alloc/free, current-context access, and hardware-device lookup.

## Control Flow
The header changes debug macro behavior with `CONFIG_DEBUG_FS`: when enabled, debug output is gated by exported debugfs-tunable variables; otherwise it maps directly to `dev_dbg`.

## Dependencies
Includes Linux types and DMA direction headers, and forward-declares decoder context/device types. Implementation includes decoder and encoder private headers to resolve generic pointers.

## Integration Points
Included by decoder private header and common implementation. Logging macros are used throughout decoder, firmware, debugfs, interrupt, and PM paths. Memory helpers support firmware/interface allocations.

## Risks
Debug macros evaluate platform-device pointers and should only be used with valid device objects. The generic utility APIs intentionally accept `void *priv` for decoder or encoder, so instance type layout must remain compatible.

## Test/Build Signals
Build signal is successful macro/prototype use across vcodec objects. Runtime signal is useful debugfs-tunable logging and balanced memory allocation diagnostics.
