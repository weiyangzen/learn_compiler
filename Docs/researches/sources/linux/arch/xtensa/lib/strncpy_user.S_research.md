# Research: sources/linux/arch/xtensa/lib/strncpy_user.S

**Purpose**
Implements `__strncpy_user`, copying a NUL-terminated user string into kernel memory with bounded length and explicit fault handling.

**Important APIs/Data Structures**
- Exported entry `__strncpy_user`.
- Fault fixups returning `-EFAULT`.
- Endian-specific byte-mask constants for zero-byte detection inside loaded words.

**Control Flow**
The routine aligns the source, selects a fast word-copy path when possible, detects zero bytes within words to stop after the terminator, and falls back to byte copying when the destination is unaligned. On fault it returns `-EFAULT`; on success it returns the copied string length or the full bound if the buffer filled.

**Dependencies**
- Xtensa uaccess exception macros, endian layout, and Linux `-EFAULT` constant.

**Integration Points**
- Linked only when `CONFIG_ARCH_HAS_STRNCPY_FROM_USER` is enabled, allowing generic kernel code to use the architecture-optimized implementation.

**Risks**
- Combines alignment, termination detection, and fault handling in assembly, which is notoriously easy to regress.
- Return semantics differ between full-buffer and terminated-string cases and must match generic expectations exactly.

**Test/Build Signals**
- Build signal: conditionally added by the Xtensa lib Makefile.
- Runtime signal: faults map to `-EFAULT`; no extra logging exists.
