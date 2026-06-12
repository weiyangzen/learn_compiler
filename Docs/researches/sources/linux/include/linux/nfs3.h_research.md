# Research: sources/linux/include/linux/nfs3.h

## Purpose
Provides NFSv3 protocol definitions needed by kernel code beyond the UAPI header.

## Important APIs/Data Structures
Includes UAPI NFSv3 constants and defines `NFS3_POST_OP_ATTR_WORDS` as 22 32-bit words for post-operation attribute XDR sizing.

## Control Flow
No runtime control flow exists in this header. The sizing constant is used by XDR encode/decode and buffer accounting paths.

## Dependencies
Depends directly on `uapi/linux/nfs3.h`.

## Integration Points
Used by NFSv3 client/server XDR and filesystem code that needs post-op attribute buffer sizing.

## Risks
The word count must remain aligned with the NFSv3 post-op attribute wire format. Incorrect sizing can under- or over-account XDR buffers.

## Test/Build Signals
Compile NFSv3 support and run NFSv3 attribute-heavy operations such as lookup, create, remove, and write/commit to exercise post-op attribute decoding.
