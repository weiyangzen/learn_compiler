# Research: sources/linux/include/dt-bindings/clock/microchip,mpfs-clock.h

**Purpose:** Defines device-tree clock IDs for Microchip PolarFire SoC main clocks and Clock Conditioning Circuitry outputs.

**Important APIs/data structures:** Main IDs include `CLK_CPU`, `CLK_AXI`, `CLK_AHB`, peripheral clocks for MAC, MMC, UART, SPI, I2C, CAN, USB, RTC, QSPI, GPIO, DDRC, FIC, Athena, and CFM, plus MSS PLL aliases. A separate CCC namespace defines `CLK_CCC_PLL*`, `CLK_CCC_DLL*`, and their output clocks.

**Control flow:** The header is macro-only. Its values are used as indexes by clock provider implementations and by DTS clock specifiers.

**Dependencies:** It has no includes and is guarded by `_DT_BINDINGS_CLK_MICROCHIP_MPFS_H_`.

**Integration points:** It connects MPFS core, bus, peripheral, fabric-interface, MSS PLL, and CCC clock providers to device-tree consumers.

**Risks:** `CLK_MSSPLL` and `CLK_MSSPLL0` deliberately alias ID `34`, and ID `38` is reserved for MSS PLL internals. Consumers must not assume every number is a unique public clock.

**Test/build signals:** MPFS DTB compilation, driver table validation around reserved/aliased IDs, and CCC provider build coverage are the key signals.
