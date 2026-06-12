# Research: sources/linux/drivers/gpu/drm/ast/ast_reg.h

## Purpose
`ast_reg.h` centralizes AST VGA I/O and DisplayPort-related register offsets and bit definitions used by the AST DRM modesetting code.

## Important APIs/Data Structures
The file defines no functions or structures. It provides symbolic constants for the AST I/O MM window, VGA sequencer/CRT controller ports, password values, memory-size masks, DVO enable bits, VRAM initialization status, transmitter-type encodings, DisplayPort status/control bits, and refresh/status fields.

## Control Flow
There is no runtime control flow. The constants are consumed by register read/modify/write paths elsewhere to unlock CRTC registers, detect BMC-initialized VRAM, identify attached transmitters, and control DP video/PHY/EDID state.

## Dependencies
The only direct dependency is `<linux/bits.h>` for `BIT()` and `GENMASK()`.

## Integration Points
AST connector, CRTC, POST, and DP code include these definitions when touching VGA-compatible registers. `AST_IO_VGACRD1_TX_TYPE_MASK` and related values integrate firmware-reported transmitter detection with output selection.

## Risks
This header encodes hardware ABI values. A wrong mask or bit shift can silently break register programming, especially for VGA enable, MMIO enable, VRAM readiness, or DP video-enable bits. Because it is shared, mistakes have wide blast radius.

## Test/Build Signals
Build coverage is mostly compile-time include validation. Runtime signals include correct transmitter detection, successful DP link/video enable, proper VRAM-ready detection, working cursor mode bits, and no regressions in VGA register access.
