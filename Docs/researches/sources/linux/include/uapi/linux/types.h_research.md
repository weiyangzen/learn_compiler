# Research: sources/linux/include/uapi/linux/types.h

## Purpose
This header is the central Linux UAPI type bridge. It exposes fixed-width kernel integer aliases, endian-annotated types, checksum types, aligned 64-bit ABI types, and poll mask typing for userspace-visible structures.

## Important APIs/Data Structures
It includes `asm/types.h` and `linux/posix_types.h`, optionally defines aligned `__s128` and `__u128`, declares `__bitwise` annotations for sparse, and exports `__le16`, `__be16`, `__le32`, `__be32`, `__le64`, `__be64`, `__sum16`, `__wsum`, `__aligned_u64`, `__aligned_s64`, `__aligned_be64`, `__aligned_le64`, and `__poll_t`.

## Control Flow
There is no runtime control flow. The preprocessor selects warning behavior for non-exported userspace inclusion, sparse annotations, and assembly exclusion.

## Dependencies
It depends on architecture-provided `asm/types.h` and POSIX type definitions.

## Integration Points
Nearly every UAPI structure in this work item depends on these aliases for stable layout across architectures.

## Risks
Alignment macros are critical for 32-bit and 64-bit compatibility. Changing typedefs, warnings, or sparse annotations can create broad ABI and build fallout.

## Test/Build Signals
Build signals include exported-header installation, userspace compilation, sparse compatibility, and structure layout checks on both 32-bit and 64-bit targets.
