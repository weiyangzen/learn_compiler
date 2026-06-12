# Research: sources/linux/include/dt-bindings/clock/mediatek,mtmips-sysc.h

**Purpose:** Defines clock IDs for legacy Ralink/MediaTek MIPS system controllers, including RT2880, RT305X, RT3352, RT3883, RT5350, MT7620, and MT76X8 families.

**Important APIs/data structures:** The API is a set of family-prefixed macros such as `RT2880_CLK_*`, `RT305X_CLK_*`, `RT3352_CLK_*`, `RT3883_CLK_*`, `RT5350_CLK_*`, `MT7620_CLK_*`, and `MT76X8_CLK_*`. The constants identify CPU, bus, timer, watchdog, UART, I2C, SPI, Ethernet, PCIe, WMAC, and related SoC clocks.

**Control flow:** The header has no logic. It exposes integer IDs used by DTS files and the mtmips system clock provider.

**Dependencies:** The file is standalone and protected by `_DT_BINDINGS_CLK_MTMIPS_H`.

**Integration points:** It binds older MIPS-based router SoC clock consumers to the shared system controller clock provider.

**Risks:** Several SoC families have overlapping names but different valid ranges. Using a macro from the wrong family can still compile while producing the wrong clock index.

**Test/build signals:** Build affected MIPS DTBs and verify each supported family clock driver uses the family-specific maximum range expected by this binding.
