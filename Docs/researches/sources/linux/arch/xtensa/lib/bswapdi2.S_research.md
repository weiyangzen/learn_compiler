# Research: sources/linux/arch/xtensa/lib/bswapdi2.S

**Purpose**
Supplies a 64-bit byte-swap helper for architectures/toolchains that need a runtime routine.

**Important APIs/Data Structures**
- Entry/export `__bswapdi2`.

**Control Flow**
The routine uses Xtensa `src`/shift operations to reorder bytes inside each 32-bit half and then swaps the halves before returning the 64-bit result.

**Dependencies**
- Xtensa bit-manipulation instructions and ABI macros.

**Integration Points**
- Available to compiler-generated code that lowers 64-bit byte swaps into a libcall.

**Risks**
- The helper assumes a specific register-pair return convention; subtle ABI mismatches break only multiword byte-swap callers.
- No validation exists in the file itself.

**Test/Build Signals**
- Build signal: exported support routine `__bswapdi2`.
- Runtime signal: correctness only visible through callers using 64-bit endian conversion.
