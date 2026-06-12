# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/crt_endian.h

**Purpose:** Provides ARM double-word register aliases that hide endianness differences for assembly helpers.
**Important APIs/data structures:** Defines aliases such as `xl`, `xh`, `yl`, and `yh` to map low/high double words onto `r0`-`r3` appropriately.
**Control flow:** Preprocessor-only header selects alias mapping based on target byte order.
**Dependencies:** Used by ARM assembly files that manipulate double-precision values as GPR pairs.
**Integration points:** Shared by double arithmetic, division, and comparison helpers.
**Risks:** A wrong alias mapping breaks every double helper on big-endian or mixed-endian ARM targets.
**Test/build signals:** Big- and little-endian assembly builds plus numerical tests for double helpers validate this header.
