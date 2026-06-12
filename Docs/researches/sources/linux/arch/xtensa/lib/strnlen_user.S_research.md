# Research: sources/linux/arch/xtensa/lib/strnlen_user.S

**Purpose**
Computes the bounded length of a user string, including the trailing NUL in the returned count, with assembly fast paths and access fixups.

**Important APIs/Data Structures**
- Exported entry `__strnlen_user`.
- Endian-specific mask constants and `.fixup` handler returning zero on access failure.

**Control Flow**
The helper aligns the user pointer, scans whole words for zero bytes using byte masks, handles the trailing short tail explicitly, and returns the count including the terminator. If a load faults, the `.fixup` path returns zero.

**Dependencies**
- Xtensa alignment/loop instructions and uaccess exception fixup support.

**Integration Points**
- Used by generic usercopy/string code paths that want an architecture-optimized bounded length probe.

**Risks**
- Returning zero on fault is part of the ABI contract here; mixing it with string-length semantics is subtle for callers.
- Alignment-heavy assembly can fail only on odd user addresses or unusual bounds, making bugs sporadic.

**Test/Build Signals**
- Build signal: always linked from the Xtensa lib Makefile.
- Runtime signal: silent zero return on fault, otherwise only caller-visible length results.
