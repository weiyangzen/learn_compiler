# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pppcielanes.h

## Purpose
`pppcielanes.h` is the public declaration header for PCIe lane-width encoding and decoding helpers in the PowerPlay hardware-manager area.

## Important APIs/data structures
- `encode_pcie_lane_width(uint32_t num_lanes)` exposes physical-lane-count to encoded-selector conversion.
- `decode_pcie_lane_width(uint32_t num_lanes)` exposes encoded-selector to physical-lane-count conversion.
- The file defines only an include guard and extern prototypes; it does not define local structures or constants.

## Control flow
There is no runtime control flow in the header. It only establishes the compile-time interface implemented by `pppcielanes.c`.

## Dependencies
The prototypes use `uint8_t` and `uint32_t`, so including translation units must already have suitable fixed-width integer typedefs in scope or include this after headers that provide them. In this codebase, the `.c` file includes `<linux/types.h>` before this header.

## Integration points
PowerPlay table parsing and PCIe DPM configuration code can include this header when they need the lane encoding helpers. The interface is deliberately narrow, making it a shared utility rather than an owner of PCIe policy.

## Risks
The header does not document valid input ranges or include the type header that defines `uint8_t` and `uint32_t`. That makes the API easy to misuse from standalone code, and the lack of range documentation mirrors the unchecked table lookup behavior in the implementation.

## Test/build signals
The most important build signal is that any new include site compiles with fixed-width integer types already available. Unit-style tests should include both this header and the implementation behavior to verify the intended valid ranges.
