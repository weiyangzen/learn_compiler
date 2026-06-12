# Research: sources/linux/include/linux/usb/cdc.h

## Purpose
This header provides common CDC descriptor parsing support and shared kernel definitions layered on top of UAPI CDC constants.

## Important APIs/Data Structures
`CDC_PHONET_MAGIC_NUMBER` marks an unofficial descriptor pattern. `struct usb_cdc_parsed_header` stores pointers to discovered CDC functional descriptors, including union, header, call management, ACM, country, network terminal, Ethernet, DMM, MDLM, OBEX, NCM, MBIM, and MBIM extended descriptors. `cdc_parse_cdc_header` fills that structure.

## Control Flow
Callers pass a descriptor buffer and interface; parser code scans class-specific descriptors and records recognized pointers plus the Phonet magic flag.

## Dependencies
It includes `uapi/linux/usb/cdc.h` and forward declares `struct usb_interface`.

## Integration Points
CDC ACM, Ethernet, NCM, MBIM, OBEX, and modem-style drivers use this parser to avoid duplicating descriptor scanning.

## Risks
Descriptor buffers must be length-validated. Multiple descriptors of the same type and vendor quirks can affect which pointer is retained.

## Test/Build Signals
Signals include CDC driver builds and enumeration tests with ACM/NCM/MBIM devices and malformed extra descriptors.
