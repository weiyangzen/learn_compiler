# Research: sources/linux/arch/xtensa/lib/bswapsi2.S

**Purpose**
Implements 32-bit byte swap as a small assembly helper.

**Important APIs/Data Structures**
- Entry/export `__bswapsi2`.

**Control Flow**
Builds the swapped word with `src` operations after an `ssai 8` setup, then returns the reordered 32-bit value.

**Dependencies**
- Xtensa shift-source instructions and ABI wrapper macros.

**Integration Points**
- Used to satisfy compiler libcalls for 32-bit byte swapping.

**Risks**
- Tiny helper, but any ISA assumption change would affect every caller because there is no C fallback in this file.
- No self-test or range checks.

**Test/Build Signals**
- Build signal: exported library symbol `__bswapsi2`.
- Runtime signal: failures present as wrong endian conversion in callers.
