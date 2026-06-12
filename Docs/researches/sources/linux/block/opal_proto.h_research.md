# Research: sources/linux/block/opal_proto.h

## Purpose
This header defines the on-wire constants and packet layouts for TCG Opal and related self-encrypting-drive protocols used by the block-layer Opal support. It is a protocol contract header rather than executable logic.

## Important APIs/Data Structures
- Enumerations such as `enum opal_uid`, `enum opal_method`, `enum opal_token`, and `enum opal_lockingstate` provide symbolic indices and protocol values for Opal tables, methods, and tokenized data streams.
- Macro constants define token encodings, feature masks, COMIDs, UID lengths, and special semantics such as `MBR_ENABLED_MASK` or `LOCKING_SUPPORTED_MASK`.
- Packet header structs `struct opal_compacket`, `struct opal_packet`, `struct opal_data_subpacket`, and `struct opal_header` describe the layered transport framing.
- Discovery-feature structs like `struct d0_tper_features`, `struct d0_locking_features`, `struct d0_geometry_features`, `struct d0_opal_v100`, and `struct d0_opal_v200` mirror the discovery page data returned by compliant devices.

## Control Flow
- There is no runtime control flow in this file. Its effect is to give C code stable field layouts and symbolic values for parsing discovery payloads and composing Opal method invocations.
- Callers typically index UID and method tables with the enums here, emit token streams using the token constants, and cast discovery buffers to the packed structs defined here.

## Dependencies
- Includes only `<linux/types.h>` and otherwise stands alone as a packed protocol-definition header.
- Assumes big-endian field annotations and packed layout support from the kernel type system.

## Integration Points
- Consumed by block Opal support code such as `sed-opal.c` and any helper that speaks TCG storage protocols over the block security command path.
- Forms part of the ABI contract between kernel parser code and device firmware responses.

## Risks
- Because this file encodes wire layouts, incorrect field widths, packing, or enum values would break protocol interoperability in ways that are hard to diagnose.
- Several structures represent external specifications directly, so accidental edits are high risk even if they compile cleanly.

## Test/Build Signals
- Build success mainly validates that the packed structs and enums remain syntactically correct.
- Runtime confidence comes from Opal discovery parsing, session establishment, locking-range manipulation, and feature-mask interpretation in the code that includes this header.
