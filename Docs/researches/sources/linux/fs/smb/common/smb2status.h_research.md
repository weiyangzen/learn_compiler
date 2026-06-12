# Research: sources/linux/fs/smb/common/smb2status.h

## Purpose
This header is the shared SMB2/SMB3 NTSTATUS catalog used by SMB client and server code to express Windows network/protocol status values in little-endian wire format. It mirrors MS-ERREF style status constants and annotates many definitions with the POSIX errno expected by the SMB2 error mapping generator.

## Important APIs/Data Structures
The main data structure is `struct ntstatus`, which separates the facility/severity field from the code field using `__le32` members. The rest of the file is macro data: `STATUS_SEVERITY_*` plus hundreds of `STATUS_*` constants such as `STATUS_SUCCESS`, `STATUS_TIMEOUT`, `STATUS_BUFFER_OVERFLOW`, `STATUS_ACCESS_DENIED`, and the SMB-specific `STATUS_SMB_NO_PREAUTH_INTEGRITY_HASH_OVERLAP`.

## Control Flow
There is no executable control flow. Compile-time consumers include the header and compare or assign NTSTATUS constants directly. The comments after definitions are data inputs for generation of `smb2_error_map_table`, so the practical flow is definition, generated mapping, then runtime conversion between SMB status and Linux errno elsewhere.

## Dependencies
The file depends on kernel endian conversion helpers such as `cpu_to_le32()` and `__constant_cpu_to_le32()`, and on Linux errno names in comments for generated mapping intent. It does not include headers itself, so includers must already be in the kernel SMB/common context that provides fixed-width and endian types.

## Integration Points
SMB request handlers, authentication paths, filesystem operations, and management operations use these constants for response headers and error translation. The final preauth-integrity status integrates specifically with SMB 3.1.1 negotiation behavior.

## Risks
The file is large declarative protocol data, so the main risks are wrong numeric values, wrong endian form, or stale errno annotations that generate incorrect POSIX mappings. Duplicate aliases are intentional in some cases, but accidental duplicates would be hard to spot manually.

## Test/Build Signals
Build signals are compiler acceptance of includers and any generated SMB2 error map that consumes the trailing errno comments. Useful runtime signals are SMB protocol tests that assert exact NTSTATUS responses for common failure paths and SMB 3.1.1 negotiation/preauth failures.
