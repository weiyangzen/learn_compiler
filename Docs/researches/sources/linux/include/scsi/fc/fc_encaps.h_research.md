# Research: sources/linux/include/scsi/fc/fc_encaps.h

## Purpose
`fc_encaps.h` defines Fibre Channel frame encapsulation constants, RFC 3643 encapsulation header layout, SOF/EOF delimiter encodings, and helper routines for deriving class and sequence properties from SOF values.

## Important APIs/Data Structures
`struct fc_encaps_hdr` is the 32-byte encapsulation header with protocol/version redundancy, protocol-specific data, length/flags and complement, timestamp, CRC, and encoded SOF. Constants describe minimum and maximum encapsulated frame lengths and the current encapsulation version.

Enums `fc_sof`, `fc_eof`, and `fc_class` define Fibre Channel delimiter values and service classes. Helpers include `fc_sof_needs_ack()`, `fc_sof_normal()`, `fc_sof_class()`, and `fc_sof_is_init()`.

## Control Flow
Encapsulation producers fill `fc_encaps_hdr`, encode SOF/EOF with redundant complement macros, append FC frame content, and terminate with EOF. Consumers validate version/length/complement fields, interpret SOF/EOF, and derive class/ACK behavior through the inline helpers.

## Dependencies
The header depends on FC payload sizing from other FC headers, fixed-width kernel UAPI types, and packed enum values for wire delimiters.

## Integration Points
`fc_frame.h` includes this header for SOF/class helpers. FCoE/FCIP-style transport code uses these definitions when carrying native FC frames over another medium.

## Risks
The macros `FC_XYXY` and `FC_XYNN` reference `FCIP_XY`, which is not defined in this file; consumers must ensure the macro environment is correct or this path may fail if used. Wire-format lengths, complements, and SOF/EOF encodings must be exact for interoperability.

## Test/Build Signals
Build signals include consumers compiling any SOF/EOF encoding macros they use. Runtime signals include frame length validation, correct class detection, correct ACK requirement decisions, and interoperability with RFC 3643 encapsulation peers.
