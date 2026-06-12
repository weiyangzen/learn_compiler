# Research: sources/linux/include/linux/soc/apple/sart.h

## Purpose
Exposes the Apple SART DMA address-filter API. SART allows or blocks physical memory regions for DMA but does not perform address remapping.

## Important APIs/Data Structures
Opaque `struct apple_sart` is acquired with `devm_apple_sart_get()`. `apple_sart_add_allowed_region()` and `apple_sart_remove_allowed_region()` manage allowed physical address ranges by base and size.

## Control Flow
A DMA-capable coprocessor driver obtains a SART handle, adds host memory regions before handing them to hardware or firmware, then removes regions when DMA is complete or the device is torn down.

## Dependencies
Depends on `struct device`, error-pointer conventions, and `phys_addr_t`.

## Integration Points
RTKit-backed coprocessor and DMA clients use this API before firmware accesses host memory.

## Risks
Missing an add causes DMA faults; missing a remove leaves memory accessible longer than intended. Region alignment and overlap behavior must match SART hardware.

## Test/Build Signals
Build signals are Apple DMA clients compiling with SART support. Runtime signals include successful add/remove operations and DMA completing only for allowed regions.
