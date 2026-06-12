# Research: sources/linux/arch/arm64/include/asm/asm-prototypes.h

## Purpose
This header exposes assembly-visible function prototypes needed for arm64 modversioning and generic assembly/C interoperability. It is the place Kbuild consults when generating symbol CRCs for exported assembly functions.

## Important APIs/Data Structures
- Includes architecture and generic prototype headers such as `asm/ftrace.h`, `asm/string.h`, `asm/uaccess.h`, and `asm-generic/asm-prototypes.h`.
- Declares helper functions `__ashlti3`, `__ashrti3`, and `__lshrti3`.
- Declares `__hwasan_tag_mismatch`, with a comment noting the prototype is only approximate because the real calling convention is custom.

## Control Flow
- No executable logic; the file exists to declare symbols consistently for build tooling and C compilation.

## Dependencies
- Depends on the Kbuild modversions flow described in the comment and on the included generic prototype sets.

## Integration Points
- Consumed automatically by Kbuild for exported assembly symbol CRC generation.
- Serves as the arm64 augmentation layer over `asm-generic/asm-prototypes.h`.

## Risks
- Missing or inaccurate prototypes can produce incorrect modversion CRCs or misleading C declarations.
- The `__hwasan_tag_mismatch` comment highlights that not every assembly entry point maps cleanly onto a normal C prototype.

## Test/Build Signals
- Build-time symbol versioning is the main signal; incorrect declarations show up as CRC mismatches or export issues.
- There are no direct runtime semantics in this header.
