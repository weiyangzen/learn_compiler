# Research: sources/linux/arch/xtensa/lib/lshrdi3.S

**Purpose**
Supplies the software helper for logical right shift of 64-bit values.

**Important APIs/Data Structures**
- Entry/export `__lshrdi3`.
- Endian-specific aliases for the high and low halves.

**Control Flow**
For counts below 32 it shifts the low half from the concatenated 64-bit source and logically shifts the high half. For counts of 32 or more it moves the high word into the low result and zeroes the high result.

**Dependencies**
- Xtensa shift instructions and ABI wrappers.

**Integration Points**
- Compiler support routine linked from the Xtensa lib objects.

**Risks**
- As with the other multiword shift helpers, ABI/endian assumptions are critical and unchecked.
- Only used in code paths that lower to a libcall, so issues may hide until toolchain/config changes.

**Test/Build Signals**
- Build signal: exported library symbol `__lshrdi3`.
- Runtime signal: wrong results in 64-bit bit-manipulation callers.
