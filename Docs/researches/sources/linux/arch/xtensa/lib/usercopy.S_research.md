# Research: sources/linux/arch/xtensa/lib/usercopy.S

**Purpose**
Implements the core Xtensa usercopy primitive `__xtensa_copy_user`, returning the number of uncopied bytes while handling alignment and access faults.

**Important APIs/Data Structures**
- Exported entry `__xtensa_copy_user`.
- Assembly fixup that converts partial progress into “bytes not copied”.

**Control Flow**
The routine aligns the destination, chooses among aligned word-copy, unaligned-source shift-copy, or byte-copy loops, and copies forward in 16/8/4/2/1-byte chunks. Any load/store fault branches to the `.fixup` section, which computes `original_len - bytes_copied` and returns that residual.

**Dependencies**
- Xtensa loop/alignment/shift macros and uaccess exception-table support.

**Integration Points**
- This is the low-level building block behind higher-level copy_to/from_user style routines on Xtensa.
- It is intentionally kept separate from the HAL memcopy code so kernel-specific fault semantics are preserved across processor-configuration swaps.

**Risks**
- A subtle fixup mistake returns the wrong residual count, which can corrupt usercopy callers without obvious crashes.
- Alignment-heavy fast paths are difficult to validate exhaustively and interact with CALL0/windowed ABI differences.

**Test/Build Signals**
- Build signal: always linked from Xtensa lib and exported as an architecture primitive.
- Runtime signal: callers observe residual counts; no standalone logging exists.
