# Research: sources/linux/arch/xtensa/lib/ashrdi3.S

**Purpose**
Implements signed 64-bit arithmetic right shift in software for Xtensa.

**Important APIs/Data Structures**
- Entry/export `__ashrdi3`.
- Endian-dependent `uh`/`ul` aliases for the high and low result halves.

**Control Flow**
For shift counts below 32 it shifts the low half from the concatenated high/low pair and arithmetic-shifts the high half. For counts of 32 or more it sign-extends from the original high word into both halves.

**Dependencies**
- Xtensa shift-source and arithmetic-shift instructions plus ABI helper macros.

**Integration Points**
- Compiler support routine linked from `arch/xtensa/lib/Makefile`.

**Risks**
- Sign-extension behavior is entirely manual, so off-by-one or endian mistakes produce plausible but wrong arithmetic results.
- Only exercised when compiler lowering chooses the helper, which can hide bugs until a particular config or optimization mode.

**Test/Build Signals**
- Build signal: library export `__ashrdi3`.
- Runtime signal: no explicit diagnostics; failures show up as wrong 64-bit arithmetic.
