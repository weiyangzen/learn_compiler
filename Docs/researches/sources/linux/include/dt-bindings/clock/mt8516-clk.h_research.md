# Research: sources/linux/include/dt-bindings/clock/mt8516-clk.h

**Purpose:** Defines MediaTek MT8516 clock IDs for AP mixed PLLs, infrastructure, top clock generation, and audio system clocks.

**Important APIs/data structures:** The header exports `CLK_APMIXED_*`, `CLK_IFR_*`, `CLK_TOP_*`, and `CLK_AUD_*` macros. `CLK_TOP_*` is the largest group and includes PLL-derived clocks, muxes, selectors, and peripheral source clocks; terminal macros include `CLK_APMIXED_NR_CLK`, `CLK_IFR_NR_CLK`, `CLK_TOP_NR_CLK`, and `CLK_AUD_NR_CLK`.

**Control flow:** There is no executable logic. The constants are compiled into DTS references and clock provider lookup code.

**Dependencies:** The file is standalone and guarded by `_DT_BINDINGS_CLK_MT8516_H`.

**Integration points:** It connects MT8516 PLL, infra, top mux/source, and audio clocks to Linux device-tree consumers, and it is also included by the MT8167 binding as a base.

**Risks:** MT8167 extends this file by arithmetic offsets from `CLK_APMIXED_NR_CLK` and `CLK_TOP_NR_CLK`; changing those sentinels affects dependent bindings. The large top-clock range is sensitive to insertions in the middle.

**Test/build signals:** Build MT8516 and MT8167 DTBs and clock drivers, checking that base and extension range counts remain synchronized.
