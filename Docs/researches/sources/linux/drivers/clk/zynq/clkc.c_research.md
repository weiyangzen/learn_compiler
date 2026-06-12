# Research: sources/linux/drivers/clk/zynq/clkc.c

## Purpose
This file constructs the full Zynq PS7 clock tree from SLCR registers during early boot, registering PLLs, CPU clocks, DDR clocks, peripheral clocks, FPGA clocks, debug clocks, and APER gates as a one-cell DT provider.

## Important APIs/Data Structures
- Global `clks[]` and `clk_data` store the registered clock handles and exported one-cell provider.
- Numerous `DEFINE_SPINLOCK()` instances protect different SLCR clock control registers.
- `zynq_clk_register_fclk()` builds each FPGA clock path as mux -> div0 -> div1 -> gate.
- `zynq_clk_register_periph_clk()` builds shared peripheral mux/divider/gate paths.
- `zynq_clk_setup()` is the main DT init routine registered by `CLK_OF_DECLARE`.
- `zynq_clock_init()` later locates the SLCR mapping from DT parent data and sets `zynq_clkc_base`.

## Control Flow
- `zynq_clock_init()` resolves the `xlnx,ps7-clkc` node, computes `zynq_clkc_base`, and stores it globally for early consumers.
- `zynq_clk_setup()` reads clock output names and optional external clock parents from DT, registers `ps_clk`, three PLLs, CPU derived clocks, watchdog, DDR/DCI clocks, FPGA FCLKs, peripheral clocks, GEM/CAN/debug special cases, and APER gates.
- It conditionally enables clocks whose bootloader state or DT properties require them to remain active.
- Finally it validates that no entry in `clks[]` is an error pointer and installs a one-cell provider.

## Dependencies
- Depends on Zynq-specific clock helper APIs from `linux/clk/zynq.h`, OF address parsing, MMIO access, and the common clock framework.

## Integration Points
- Exposes the entire PS7 clock topology to DT consumers through `of_clk_src_onecell_get`.
- Consumes optional external clock inputs by matching names like `gem0_emio_clk`, `trace_emio_clk`, and `mio_clk_##`.

## Risks
- The file mixes early global base setup with later `CLK_OF_DECLARE` registration, so ordering assumptions are strict.
- Many allocations are manual and early-init only; failures end in `BUG()`, reflecting a hard requirement that the clock tree be fully constructed.
- Hardware topology is encoded procedurally with many register constants, making maintenance difficult.

## Test/Build Signals
- Build success requires the Zynq clock framework helpers and OF support.
- Runtime signals are successful early boot initialization, correct provider registration, and working derived clock lookups for PS7 peripherals.
