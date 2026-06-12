# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_uread4.S

**Purpose:** Implements ARM EABI unaligned 4-byte read helper.
**Important APIs/data structures:** Exports `__aeabi_uread4`; reads from address in `r0` and returns the assembled 32-bit value in `r0`.
**Control flow:** Loads four bytes and assembles them with shifts/adds or ORs, with separate little- and big-endian layouts and Thumb1-specific instruction constraints.
**Dependencies:** Includes `../assembly.h`; uses `__BYTE_ORDER__` and Thumb feature macros.
**Integration points:** Called for ABI-mandated unaligned word loads on targets that cannot issue direct unaligned accesses.
**Risks:** Endianness handling is the primary correctness risk.
**Test/build signals:** Byte-pattern tests on little- and big-endian builds should verify exact reconstruction.
