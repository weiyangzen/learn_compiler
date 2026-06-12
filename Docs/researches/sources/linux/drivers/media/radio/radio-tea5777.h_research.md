# Research: sources/linux/drivers/media/radio/radio-tea5777.h

## Purpose
`radio-tea5777.h` defines the public in-kernel interface for board drivers that use the shared TEA5777 tuner implementation in `radio-tea5777.c`.

## Important APIs/Data Structures
`struct radio_tea5777_ops` requires `write_reg()` for the 6-byte write register and `read_reg()` for the 3-byte read register. `struct radio_tea5777` embeds V4L2 file operations, video device, control handler, mutex, cached register values, band/frequency/audio/seek state, board-specific flags, operation callbacks, private data, and card/bus strings. Exported function prototypes are `radio_tea5777_init()`, `radio_tea5777_exit()`, and `radio_tea5777_set_freq()`.

## Control Flow
The header does not implement runtime flow, but its contract drives the sequence: board code allocates and fills `struct radio_tea5777`, sets transport callbacks and metadata, calls init to register the radio node, uses `radio_tea5777_set_freq()` on resume or direct retune, and calls exit on disconnect/remove.

## Dependencies
It depends on V4L2 headers for controls, device, video device, and file operations. It is included by the TEA5777 core and board-specific transports.

## Integration Points
The header is the boundary between generic tuner logic and hardware-specific register transport. Fields such as `has_am`, `write_before_read`, `private_data`, `card`, and `bus_info` let USB or platform drivers adapt the generic implementation to board behavior.

## Risks
The structure exposes internal state directly to board drivers, so incorrect initialization can break V4L2 registration, seek ranges, AM support, or read-before-write behavior. The callbacks must preserve the byte ordering documented in comments.

## Test/Build Signals
Build failures would appear in TEA5777 users if fields or prototypes diverge. Runtime validation is indirect: board drivers using this header should successfully initialize, tune, read status, and exit without touching generic internals incorrectly.
