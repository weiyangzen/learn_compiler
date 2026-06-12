# Research: sources/linux/include/linux/usb/irda.h

## Purpose
Defines USB IrDA bridge class constants, descriptor layout, and capability bit masks.

## Important APIs/Data Structures
Constants cover the IrDA subclass, class-specific requests (`RECEIVING`, `CHECK_MEDIA_BUSY`, `RATE_SNIFF`, `UNICAST_LIST`, `GET_CLASS_DESC`), class descriptor type, supported data sizes, window sizes, turnaround times, baud rates, and feature flags. The class descriptor structure records descriptor type/length, baud/data/window/turnaround capabilities, extra BOFs, and turnaround delay.

## Control Flow
An IrDA USB driver parses the class-specific descriptor, selects mutually supported link parameters, and sends class requests over control endpoints to manage receive state, media busy checks, and IrDA-specific configuration.

## Dependencies
Depends only on USB class conventions and fixed-size integer types supplied by kernel headers included by consumers.

## Integration Points
Used by USB-to-IrDA bridge drivers and the IrDA networking stack to interpret device capabilities and class requests.

## Risks
Capability fields are bit masks, so drivers must choose supported combinations carefully and reject unsupported rate/window/turnaround choices. Descriptor packing and USB byte order matter for control-transfer parsing.

## Test/Build Signals
Signals include successful descriptor parsing, correct class request values on the wire, negotiation across multiple baud/window settings, and operation with bridges exposing minimal capability masks.
