# Research: sources/linux/include/dt-bindings/clock/meson8b-clkc.h

**Purpose:** Defines device-tree clock IDs for the Amlogic Meson8b clock controller.

**Important APIs/data structures:** The public API is the `CLKID_*` macro set. It covers fixed and video PLLs, FCLK dividers, CPU clocks, NAND/SD/eMMC, audio, HDMI, VPU, VDEC, Mali, video clock trees, transport stream clocks, and generated enable IDs up to `CLKID_HDMI_PLL_DCO_IN`.

**Control flow:** There is no runtime flow. Consumers use these constants as indexes into Meson8b clock provider tables.

**Dependencies:** The header is standalone and guarded by `__MESON8B_CLKC_H`.

**Integration points:** It connects Meson8b clock consumers in device tree to the SoC clock controller driver, especially display, video, storage, audio, and CPU-related clocks.

**Risks:** Several clock IDs are intentionally absent at the low end, with the first listed public macro starting at `2`. Driver arrays and DTS authors must preserve the existing numbering gaps.

**Test/build signals:** DTB builds for Meson8b boards and clock driver compile tests should catch missing symbols; runtime boot logs can expose unresolved clocks.
