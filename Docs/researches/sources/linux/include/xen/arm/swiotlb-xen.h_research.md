# Research: sources/linux/include/xen/arm/swiotlb-xen.h

## Purpose
This header provides the ARM Xen SWIOTLB detection hook.

## Important APIs/Data Structures
It defines one inline API, `xen_swiotlb_detect`, which currently returns 1. There are no data structures.

## Control Flow
Callers use `xen_swiotlb_detect` during DMA initialization to decide whether Xen SWIOTLB support should be considered present on ARM.

## Dependencies
The header has no includes and depends only on the caller's DMA/SWIOTLB initialization logic interpreting the boolean-like return value.

## Integration Points
It integrates ARM Xen builds with generic Xen SWIOTLB code by always advertising detection success through the architecture hook.

## Risks
Returning 1 unconditionally is simple but places responsibility on later code to decide actual DMA constraints. If reused outside Xen ARM context, it could over-enable SWIOTLB handling.

## Test/Build Signals
Build signal is successful inclusion by ARM Xen DMA code. Runtime signals include SWIOTLB initialization paths being reachable and DMA mappings succeeding for devices that require bounce buffering.
