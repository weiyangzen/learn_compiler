# Research: sources/linux/include/dt-bindings/clock/mt7621-clk.h

**Purpose:** Defines clock IDs for the MediaTek/Ralink MT7621 clock controller binding.

**Important APIs/data structures:** The single namespace `MT7621_CLK_*` covers crystal, CPU, bus, fixed-rate clocks, timer, watchdog, I2C, SPI, UARTs, Ethernet, PCIe, crypto, SD host, and `MT7621_CLK_MAX`.

**Control flow:** There is no runtime control flow. The IDs are compile-time constants used by DTS and the MT7621 clock provider.

**Dependencies:** It is standalone and guarded by `_DT_BINDINGS_CLK_MT7621_H`.

**Integration points:** It binds MT7621 router SoC core, peripheral, networking, PCIe, crypto, and storage clocks into the Linux common clock framework.

**Risks:** `MT7621_CLK_MAX` is a count-style sentinel, so adding clocks requires keeping it synchronized. The simple contiguous namespace makes renumbering especially ABI-sensitive.

**Test/build signals:** MT7621 DTB compilation and provider array size checks against `MT7621_CLK_MAX` are the main signals.
