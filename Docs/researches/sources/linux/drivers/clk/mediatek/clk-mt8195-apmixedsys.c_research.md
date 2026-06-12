# Research: sources/linux/drivers/clk/mediatek/clk-mt8195-apmixedsys.c

## Purpose
- This file implements the MediaTek analog mixed-signal PLL root provider for the SoC-specific block described by `clk-mt8195-apmixedsys.c`.
- Its main job is to describe PLL or PLL-with-FHCTL state so the Common Clock Framework can expose root clocks with SoC-specific register layouts.

## Important APIs/Data Structures
- It describes `23` PLL entries through `struct mtk_pll_data` records.
- `GATE_APMIXED` wraps `GATE_MTK` for inverted no-setclr gate ops.
- `apmixed_clks` declares 1 clock gate entries such as `pll_ssusb26m` and ties them to parents such as `clk26m`.
- `plls` declares 23 PLL descriptions with SoC-specific register offsets and tuning metadata.
- `pllfhs` adds 10 FHCTL companion entries that pair selected PLLs with frequency-hopping control registers.

## Control Flow
- `clk_mt8195_apmixed_probe()` allocates onecell state, parses FHCTL data from the sibling fhctl node, registers PLL/FHCTL pairs with `mtk_clk_register_pllfhs()`, adds any APMixed gates, and exposes the result through an OF clock provider.
- Failure paths explicitly unwind gates, PLL/FH registrations, and the onecell allocation, which is important because these PLLs are global roots for many downstream mux trees.
- Runtime selection is driven by a single compatible match and `0` descriptor object for this hardware block.
- After successful registration, the driver exposes a `clk_hw_onecell_data` provider so downstream consumers can resolve the IDs declared in the dt-binding header.
- Driver-private teardown state is stored in platform driver data, which is then used during remove-time unregistration.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mt8195-clk.h`.
- Relies on common MediaTek clock helpers from `clk-fhctl.h`, `clk-gate.h`, `clk-mtk.h`, `clk-pll.h`, `clk-pllfh.h`.
- Hooks into generic kernel frameworks through `linux/mod_devicetable.h`, `linux/platform_device.h`.
- Depends on an FHCTL companion node so frequency-hopping capable PLLs can be wired to the right control registers.

## Integration Points
- The match table binds the driver to device tree compatibles `mediatek,mt8195-apmixedsys`.
- The PLL outputs registered here act as upstream parents for top clock generators and for domain-specific blocks that reference names such as `mainpll`, `univpll`, `mmpll`, or `imgpll`.

## Risks
- The largest maintenance risk is table drift: a wrong gate bit, parent name, compatible string, or reset offset compiles cleanly but can leave the hardware block ungated, unclocked, or mismatched to device tree.
- PLL/FHCTL drivers add another failure mode: the PLLs may register, but frequency-hopping support can still misbehave if FHCTL offsets or node wiring drift from hardware reality.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by successful clock-provider registration through `of_clk_add_hw_provider()` and clean unwind behavior on any intermediate registration failure.
