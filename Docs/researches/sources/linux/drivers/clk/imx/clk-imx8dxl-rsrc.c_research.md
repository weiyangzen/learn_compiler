# Research: sources/linux/drivers/clk/imx/clk-imx8dxl-rsrc.c

## Purpose
Provides the static SCU resource whitelist used by the i.MX8DXL SCU clock layer. This file does not register clocks itself; it exports the ordered resource-ID table that another SCU clock driver consumes.

## Important APIs/Data Structures
- `static u32 imx8dxl_clk_scu_rsrc_table[]`: sorted list of SCFW resource identifiers covering SPI, UART, I2C, ADC, timer/PWM, display, storage, Ethernet, USB, audio PLL/clock resources, and the A35 CPU resource.
- `const struct imx_clk_scu_rsrc_table imx_clk_scu_rsrc_imx8dxl`: exported descriptor pairing the table pointer with its element count.

## Control Flow
- There is no runtime control flow in this file.
- The only executable effect is static initialization of the resource table and the exported wrapper structure.
- The comment requires the table to stay sorted in ascending order, which is the file's main semantic contract.

## Dependencies
- Uses resource IDs from `dt-bindings/firmware/imx/rsrc.h`.
- Depends on `struct imx_clk_scu_rsrc_table` from `"clk-scu.h"`.

## Integration Points
- Acts as a data provider for the SCU-backed i.MX clock subsystem, which can use the resource list to decide which SCFW-managed resources expose clock controls on i.MX8DXL.
- The exported symbol-level integration point is `imx_clk_scu_rsrc_imx8dxl`; other source files are expected to reference it rather than duplicating the list.

## Risks
- The file is small but fragile: an unsorted entry can break consumers that assume ascending order for lookup or iteration logic.
- Missing or extra resource IDs change which hardware blocks the SCU clock layer can manage, with no local runtime checks in this file.
- Because the file is pure data, integration failures are easy to misattribute to the consuming driver rather than the resource inventory.

## Test/Build Signals
- Build-time success mainly means the exported structure type and resource-ID constants still match upstream headers.
- Functional validation comes from the consuming SCU clock driver being able to enumerate and operate on all expected i.MX8DXL resources.
- The local comment about sorted order is the only in-file correctness signal; there is no self-validation routine here.
