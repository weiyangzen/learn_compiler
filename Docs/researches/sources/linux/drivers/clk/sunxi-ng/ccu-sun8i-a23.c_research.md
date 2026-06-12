# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-a23.c

## Purpose
This file implements the main CCU driver for the Allwinner A23 SoC. It defines the A23 PLLs, CPU and bus clocks, peripheral/module clocks, reset mappings, and the probe logic that normalizes a few hardware modes before handing control to the generic sunxi CCU framework.

## Important APIs/Data Structures
- Clock objects are mostly declared with `SUNXI_CCU_*` macros, with `struct ccu_nkmp pll_cpux_clk` used directly for the CPU PLL.
- `sun8i_a23_ccu_clks[]` is the internal object list registered with the sunxi CCU core.
- `sun8i_a23_hw_clks` exports DT-visible clock IDs using the shared `ccu-sun8i-a23-a33.h` numbering.
- `sun8i_a23_ccu_resets[]` maps reset indices to register/bit positions across MBUS, bus, audio, and USB domains.
- `sun8i_a23_ccu_desc` groups clocks and resets for `devm_sunxi_ccu_probe()`.

## Control Flow
- The file first defines PLLs and top-level buses, then gate clocks and module clocks, then the exported `clk_hw_onecell_data`, reset map, and descriptor.
- `sun8i_a23_ccu_probe()` maps the register space and applies two mandatory hardware fixups before registration.
- Probe forces the audio PLL 1x divider to `1` and forces the MIPI PLL into MIPI mode, matching the limitations described in the comments for those blocks.
- The driver then calls `devm_sunxi_ccu_probe()` and relies on the generic framework for provider and reset-controller registration.
- OF matching is straightforward: only `allwinner,sun8i-a23-ccu` is supported.

## Dependencies
- Linux clock-provider, I/O, module, and platform-driver support.
- sunxi CCU helpers from `ccu_common.h`, `ccu_reset.h`, and primitive clock headers such as `ccu_div.h`, `ccu_gate.h`, `ccu_nkmp.h`, `ccu_nm.h`, and `ccu_sdm.h`.
- Shared local index definitions in `ccu-sun8i-a23-a33.h`.

## Integration Points
- Exposes the A23 clock/reset provider to DT consumers using the compatible string `allwinner,sun8i-a23-ccu`.
- Supplies clocks to NAND, MMC, USB, display, CSI, audio, DRAM, GPU, and interconnect clients.
- Reset-controller users depend on the bit layout in `sun8i_a23_ccu_resets[]`.

## Risks
- The comments explicitly acknowledge unsupported PLL modes and the hard-coded audio divider behavior, so exact hardware naming and available rates do not always align.
- The driver depends on forced probe-time register programming; if those writes are omitted or changed, some clock objects would no longer reflect the hardware state the code assumes.
- The table-driven export path makes index alignment with `ccu-sun8i-a23-a33.h` critical.
- Unlike the A33/H3/R40 drivers, there is no CPU PLL or mux notifier setup here, so rate-change safety depends entirely on the simpler hardware assumptions.

## Test/Build Signals
- Build signals include successful compilation of the onecell export table and reset map against the shared header.
- Runtime signals include successful MMIO mapping, successful audio/MIPI fixups, and a successful `devm_sunxi_ccu_probe()`.
- Functional validation comes from client drivers obtaining expected rates and enables for buses, MMC, display, and USB-related clocks.

