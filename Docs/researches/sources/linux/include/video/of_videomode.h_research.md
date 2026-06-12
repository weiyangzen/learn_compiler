# Research: sources/linux/include/video/of_videomode.h

## Purpose
`of_videomode.h` declares a helper for reading a `struct videomode` from a device-tree node by index.

## Important APIs/Data Structures
The header forward-declares `struct device_node` and `struct videomode`, then declares `int of_get_videomode(struct device_node *np, struct videomode *vm, int index);`.

## Control Flow
A display driver passes an OF node, output videomode storage, and timing index to `of_get_videomode()`. The helper fills `vm` on success and returns an error code on failure.

## Dependencies
The file has no includes. Consumers need definitions for `struct device_node` and `struct videomode` from the relevant OF and video headers when using the filled structures.

## Integration Points
It integrates device-tree display timing data with generic `struct videomode` consumers, commonly panel, bridge, or display controller mode setup code.

## Risks
Unlike `of_display_timing.h`, this header does not provide a non-OF inline stub, so build configurations must ensure an implementation is available or avoid calling it. Index handling must match the timing list semantics used by the OF parser.

## Test/Build Signals
Build signals are successful link of any driver calling `of_get_videomode()`. Runtime signals include correct conversion from OF timing data into `struct videomode` and proper error handling for missing or out-of-range timing indices.
