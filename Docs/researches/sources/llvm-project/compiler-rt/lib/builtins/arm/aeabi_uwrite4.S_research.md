# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_uwrite4.S

**Purpose:** Implements ARM EABI unaligned 4-byte write helper.
**Important APIs/data structures:** Exports `__aeabi_uwrite4`; writes value from `r0` to pointer in `r1`.
**Control flow:** Extracts each byte with shifts and stores bytes in little- or big-endian order, then returns.
**Dependencies:** Includes `../assembly.h`; uses `__BYTE_ORDER__`.
**Integration points:** Used for ABI-mandated unaligned 32-bit stores.
**Risks:** Incorrect byte order silently corrupts serialized values.
**Test/build signals:** Store known values to unaligned buffers and compare byte layout.
