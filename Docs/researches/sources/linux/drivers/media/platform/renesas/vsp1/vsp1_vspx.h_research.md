# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_vspx.h

## Purpose
`vsp1_vspx.h` declares initialization and cleanup entry points for the Gen4 VSPX support layer.

## Important APIs/Data Structures
The public declarations are `vsp1_vspx_init(struct vsp1_device *vsp1)` and `vsp1_vspx_cleanup(struct vsp1_device *vsp1)`. The header intentionally keeps VSPX internals opaque; the concrete pipeline and exported ISP APIs live in `vsp1_vspx.c` and external media headers.

## Control Flow
The header has no executable flow. Driver probe code can call `vsp1_vspx_init()` after core VSP1 entities exist, and teardown can call `vsp1_vspx_cleanup()` to release synchronization primitives.

## Dependencies
It forward-declares `struct vsp1_device` and uses only a header guard. Consumers must include fuller VSP1 definitions before dereferencing the device.

## Integration Points
The implementation initializes a fixed RPF0/IIF/WPF0 pipeline and installs state used by the exported ISP-facing APIs. Core VSP1 probe/remove code is the expected caller.

## Risks
The header exposes only lifecycle calls, so misuse is mostly ordering-related: initialization requires RPF0, WPF0, and IIF to be allocated already; cleanup assumes initialization succeeded.

## Test/Build Signals
Compile coverage catches missing declarations or mismatched signatures. Runtime coverage should confirm probe initializes VSPX only on supported devices and cleanup does not run on uninitialized state.
