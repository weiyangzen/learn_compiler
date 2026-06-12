# Research: sources/linux/include/dt-bindings/clock/nuvoton,ma35d1-clk.h

**Purpose:** Defines the Nuvoton MA35D1 clock IDs for oscillator, PLL, divider, bus, and peripheral clock gates.

**Important APIs/data structures:** The header exports a flat numeric namespace from oscillator IDs such as `HXT`, `LXT`, `HIRC`, and `LIRC`, through PLLs and dividers, CPU/system/AXI/HCLK/PCLK clocks, AXI/AHB peripheral gates, APB peripheral gates, timers, UARTs, I2C, SPI, CAN, PWM, capture, QEI, ADC/EADC, and `CLK_MAX_IDX`.

**Control flow:** There is no runtime logic. Constants are preprocessor values used by MA35D1 DTS files and the clock driver.

**Dependencies:** It has no includes and is guarded by `__DT_BINDINGS_CLOCK_NUVOTON_MA35D1_CLK_H`.

**Integration points:** It maps nearly the full MA35D1 clock tree, including external/internal oscillators, PLLs, bus clocks, and peripheral gates, into device tree.

**Risks:** The namespace is flat and large, so preserving every numeric value is required for ABI compatibility. `CLK_MAX_IDX` must remain synchronized with the last public ID.

**Test/build signals:** MA35D1 DTB compilation and driver table size checks against `CLK_MAX_IDX` are the main signals.
