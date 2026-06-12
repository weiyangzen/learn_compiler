# Research: sources/linux/include/dt-bindings/clock/microchip,pic32-clock.h

**Purpose:** Provides clock output indices for Microchip PIC32 clock bindings.

**Important APIs/data structures:** The constants name oscillator and derived outputs such as `POSCCLK`, `FRCCLK`, `BFRCCLK`, `LPRCCLK`, `SOSCCLK`, `FRCDIVCLK`, `PLLCLK`, `SCLK`, peripheral bus clocks `PB1CLK` through `PB7CLK`, reference clocks `REF1CLK` through `REF5CLK`, `UPLLCLK`, and `MAXCLKS`.

**Control flow:** There is no logic. Values are preprocessor constants used by device-tree clock consumers.

**Dependencies:** The header is standalone and guarded by `_DT_BINDINGS_CLK_MICROCHIP_PIC32_H_`.

**Integration points:** It binds PIC32 oscillator, system, peripheral bus, USB PLL, and reference clock outputs into the common clock framework.

**Risks:** `MAXCLKS` is part of the count contract and must track the final valid ID. Generic names without a family prefix can collide if included with other broad clock headers.

**Test/build signals:** PIC32 kernel build and DTB compilation should confirm the symbols and maximum count remain consistent.
