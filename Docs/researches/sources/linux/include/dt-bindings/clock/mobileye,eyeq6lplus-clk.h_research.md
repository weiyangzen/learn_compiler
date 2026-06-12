# Research: sources/linux/include/dt-bindings/clock/mobileye,eyeq6lplus-clk.h

**Purpose:** Defines device-tree clock IDs for Mobileye EyeQ6L Plus clock controllers.

**Important APIs/data structures:** The exported `EQ6LPC_*` macros cover PLLs for CPU, DDR, peripheral, VDI, and accelerator domains; CPU/ACC/DDR/VDI OCC clocks; and peripheral clocks for eMMC, OSPI, GPIO, timer, I2C, UART, SPI, and general peripheral fabric.

**Control flow:** The file contains no executable flow. It is a compile-time symbol catalog for DTS and clock drivers.

**Dependencies:** The header is standalone and protected by `_DT_BINDINGS_CLOCK_MOBILEYE_EYEQ6LPLUS_CLK_H`.

**Integration points:** It links EyeQ6L Plus PLL, OCC, accelerator, storage, serial, timer, GPIO, and peripheral-fabric clocks to the common clock framework.

**Risks:** The compact contiguous range makes insertion in the middle ABI-breaking. Similar `PER_*` names should be matched carefully against hardware provider arrays.

**Test/build signals:** EyeQ6L Plus DTB compilation and clock driver table coverage through the final ID `EQ6LPC_VDI_OCC` are the main signals.
