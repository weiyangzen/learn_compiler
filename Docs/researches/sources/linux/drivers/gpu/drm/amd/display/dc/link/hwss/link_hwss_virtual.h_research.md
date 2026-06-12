# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_virtual.h

## Purpose
Declares the virtual HWSS no-op stream helpers and vtable getter.

## Important APIs/Data Structures
- Declares virtual stream setup, attribute setup, reset, and `get_virtual_link_hwss()`.
- Includes `link_hwss.h` for the shared HWSS contract.

## Control Flow
- No runtime control flow; behavior is implemented in `link_hwss_virtual.c`.

## Dependencies
- Consumed by virtual-link code and by FRL HWSS code that reuses no-op setup/reset functions.

## Integration Points
- Allows non-physical links to participate in the same link HWSS selection and DPMS pathways.
- Supplies helper declarations for code that wants virtual no-op behavior without depending on the C file internals.

## Risks
- The API is intentionally permissive; callers must ensure the selected link is actually virtual or otherwise does not need hardware setup.

## Test/Build Signals
- Compile success checks declaration/definition consistency.
- Runtime signal is virtual display operation without hardware side effects.
