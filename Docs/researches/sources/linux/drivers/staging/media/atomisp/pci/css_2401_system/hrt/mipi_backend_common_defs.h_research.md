# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/hrt/mipi_backend_common_defs.h

## Purpose
Defines common MIPI backend packet/data-format constants for the ISP2401 receiver.

## Important APIs/Data Structures
Includes CSI-2 data type ids, backend format type ids, repeat patterns, compression field definitions, packet header/payload bit positions, and custom decoder field layouts.

## Control Flow
No executable flow. Constants drive packet decoding and register packing in MIPI backend code.

## Dependencies
Self-contained generated-style register/protocol definition header.

## Integration Points
Included by backend-specific register definitions and CSI RX private code that configures packet LUTs and custom decoding.

## Risks
Protocol constants must match CSI-2 and hardware decoder expectations. Several comments show uncertainty for RAW16/RAW18 variants, so those paths need careful validation.

## Test/Build Signals
Build validates macro use. Runtime signals include correct decoding of RAW/YUV/RGB/embedded packets and no packet-format errors.
