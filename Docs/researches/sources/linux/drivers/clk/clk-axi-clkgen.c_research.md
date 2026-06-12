# Research: sources/linux/drivers/clk/clk-axi-clkgen.c

## Purpose
Implements the Analog Devices AXI clock-generator driver that programs FPGA MMCM parameters through a DRP interface and exposes the generated output as a CCF clock with parent selection and gated rate changes.

## Important APIs/Data Structures
- `struct axi_clkgen_limits` and `struct axi_clkgen`.
- Parameter search helpers `axi_clkgen_calc_params()` and `axi_clkgen_calc_clk_params()`.
- DRP/MMCM helpers `axi_clkgen_mmcm_read()`, `axi_clkgen_mmcm_write()`, `axi_clkgen_set_div()`, and `axi_clkgen_mmcm_enable()`.
- CCF ops `axi_clkgen_ops`.
- `axi_clkgen_setup_limits()` for device-specific VCO/PFD constraints.

## Control Flow
Probe selects default limits from OF match data, maps registers, optionally enables the AXI bus clock, gathers parent names from DT, reads the IP-core version, and either derives hardware-specific limits from FPGA identification registers or uses the default tables. It disables the MMCM, registers one `clk_hw`, and exports it as an OF provider. Runtime `set_rate()` searches `(d, m, dout)` parameters that best approximate the requested rate within device limits, programs power/filter/lock/divider MMCM registers through DRP writes, and leaves enable gating to `enable()/disable()`. `recalc_rate()` reads back MMCM divider state and reconstructs the output rate.

## Dependencies
- `linux/adi-axi-common.h` for FPGA info and core-version helpers.
- Platform driver, OF clock provider, MMIO, and generic CCF support.
- Device tree parent ordering, with a legacy path for old DTs lacking explicit `s_axi_aclk`.

## Integration Points
- OF compatibles `adi,zynqmp-axi-clkgen-2.00.a` and `adi,axi-clkgen-2.00.a`.
- Exposes one simple OF clock provider for downstream FPGA logic.
- Uses parent muxing through `AXI_CLKGEN_V2_REG_CLKSEL`.

## Risks
- Parameter search is heuristic and constrained by hard-coded MMCM tables; unsupported FPGA variants may fail or choose suboptimal rates.
- DRP busy handling returns `-EIO` on timeout, which makes the whole clock unusable.
- Parent-count validation is sensitive to legacy DT shape and the optional AXI bus clock naming convention.

## Test/Build Signals
- Built as a module platform driver.
- No self-tests are present.
- Runtime signals include probe-time device-limit validation and DRP timeout errors during MMCM access.
