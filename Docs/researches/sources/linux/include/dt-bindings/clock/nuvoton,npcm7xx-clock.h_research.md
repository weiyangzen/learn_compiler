# Research: sources/linux/include/dt-bindings/clock/nuvoton,npcm7xx-clock.h

**Purpose:** Provides Nuvoton NPCM7xx clock IDs for device-tree clock consumers.

**Important APIs/data structures:** The `NPCM7XX_CLK_*` namespace covers CPU, graphics pixel, memory controller, ADC, AHB, timer, UART, MMC, SPI, PCI, APB buses, reference and bypass clocks, and `NPCM7XX_NUM_CLOCKS`.

**Control flow:** There is no executable code. The macros provide integer indexes for the NPCM7xx clock provider.

**Dependencies:** The header is standalone and protected by `__DT_BINDINGS_CLOCK_NPCM7XX_H`.

**Integration points:** It links NPCM7xx SoC core, bus, storage, serial, graphics, PCI, and reference clock consumers to the clock controller.

**Risks:** `NPCM7XX_NUM_CLOCKS` is computed from `NPCM7XX_CLK_MCBYPCK + 1`, so changing the final clock ID changes the count automatically but still requires driver table updates. The NPCM7xx and NPCM8xx names are similar but not interchangeable.

**Test/build signals:** NPCM7xx DTB builds and provider array sizing against `NPCM7XX_NUM_CLOCKS` should be checked.
