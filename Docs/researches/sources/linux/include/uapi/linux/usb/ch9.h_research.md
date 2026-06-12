# Research: sources/linux/include/uapi/linux/usb/ch9.h

## Purpose
This header exports the core USB chapter 9 ABI: standard request codes, descriptor types, descriptor layouts, endpoint helpers, speed/device-state enums, and feature/status constants.

## Important APIs/Data Structures
It defines USB directions, request types, recipients, standard requests, device and endpoint status bits, feature selectors, descriptor type constants, device/configuration/interface/endpoint/string descriptors, SuperSpeed companion descriptors, OTG/debug/interface-association/BOS and capability descriptors, endpoint helper inline functions, speed enums, and device-state enums.

## Control Flow
USB host, gadget, and userspace code parse descriptors, build setup packets, classify endpoints using helper functions, and issue standard requests during enumeration and configuration.

## Dependencies
It depends on Linux fixed-width and endian types and is a foundational dependency for many class-specific USB headers in this work item.

## Integration Points
It integrates every USB class header, usbfs, gadgetfs, FunctionFS, raw gadget, host enumeration, and descriptor-generation code.

## Risks
This is a foundational ABI. Descriptor sizes, packed fields, endpoint bit masks, and request codes must not change. Helper predicates assume descriptors have already been validated for length.

## Test/Build Signals
Build signals include broad USB header compilation and structure layout checks. Runtime signals include successful USB enumeration, descriptor reads, endpoint classification, and standard control-transfer behavior.
