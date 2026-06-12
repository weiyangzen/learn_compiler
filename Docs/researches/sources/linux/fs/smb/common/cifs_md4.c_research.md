# Research: sources/linux/fs/smb/common/cifs_md4.c

## Purpose
This file implements the MD4 message digest algorithm for SMB/CIFS compatibility paths. It provides a small streaming API around the RFC1320 transform and exports the helpers to other GPL kernel code.

## Important APIs/Data Structures
- `struct md4_ctx` from `md4.h`: stores the working hash, buffered block, and total byte count.
- `cifs_md4_init()`: zeroes the context and installs the MD4 initial constants.
- `cifs_md4_update()`: buffers partial data, transforms complete 64-byte blocks, and advances `byte_count`.
- `cifs_md4_final()`: appends MD4 padding and bit length, emits the little-endian digest, then clears the context.
- Internal helpers `F`, `G`, `H`, `lshift`, `ROUND1`, `ROUND2`, `ROUND3`, `md4_transform()`, and `md4_transform_helper()` implement the compression rounds.

## Control Flow
Callers initialize a context, feed one or more data chunks, then finalize into a 16-byte output buffer. `update` fills any pending block first, transforms as many full blocks as possible, and stores any tail. `final` writes the `0x80` padding byte, pads to the length field, transforms one or two final blocks, converts the hash to little-endian bytes, copies it to the caller, and zeroes the context.

## Dependencies
The file uses kernel memory and endian helpers from `<linux/string.h>`, `<asm/byteorder.h>`, and related kernel headers. It depends on `md4.h` for the context and public prototypes, and uses module metadata plus `EXPORT_SYMBOL_GPL`.

## Integration Points
The common Makefile builds this file as `cifs_md4.o` under `CONFIG_SMBFS`. Other SMB client or server code can link against the exported digest functions for legacy NTLM-style compatibility where MD4 is required.

## Risks
- MD4 is insecure for new cryptographic designs; this implementation should not be reused outside protocol compatibility.
- Correct little-endian conversion is essential because MD4 specifies little-endian word processing and digest output.
- `cifs_md4_update()` accepts `unsigned int len`; very large streaming inputs depend on the `u64 byte_count` but each individual call length is bounded by that type.

## Test/Build Signals
Build signals are successful compilation of `cifs_md4.o` and resolution of exported symbols. Functional tests should compare digests against RFC1320 known-answer vectors, including empty input, single-block input, multi-block input, and inputs crossing the 56-byte padding boundary.
