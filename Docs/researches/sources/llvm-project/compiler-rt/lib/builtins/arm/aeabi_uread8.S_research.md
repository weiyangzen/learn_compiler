# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_uread8.S

**Purpose:** Implements ARM EABI unaligned 8-byte read helper.
**Important APIs/data structures:** Exports `__aeabi_uread8`; returns a 64-bit value in `r0:r1`.
**Control flow:** Loads eight individual bytes and assembles two 32-bit words according to target endianness, with alternate Thumb1 sequences.
**Dependencies:** Includes `../assembly.h`; uses byte-order and Thumb configuration macros.
**Integration points:** Runtime helper for unaligned 64-bit loads required by ARM RTABI.
**Risks:** Register-pair ordering and endianness can fail independently.
**Test/build signals:** Tests should read known 8-byte patterns from unaligned addresses under both endian modes.
