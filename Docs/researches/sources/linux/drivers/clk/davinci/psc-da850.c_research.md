# Research: sources/linux/drivers/clk/davinci/psc-da850.c

## Purpose
This file describes the DA850 PSC clock topology and legacy alias mapping. It enumerates PSC0 and PSC1 module clocks, their parent clocks, quirk flags, and the parent bulk-clock requirements for each PSC instance.

## Important APIs/Data Structures
- `struct davinci_lpsc_clk_info` arrays `da850_psc0_info` and `da850_psc1_info` define each module clock via `LPSC(...)`.
- `LPSC_CLKDEV1/2/3` tables capture the legacy `(con_id, dev_id)` aliases registered for consumer devices.
- `struct davinci_psc_init_data` instances expose parent clock lists and the init callback for platform and OF flows.

## Control Flow
- `da850_psc0_init()` and `da850_psc1_init()` call `davinci_psc_register_clocks()` for legacy registration.
- `of_da850_psc0_init()` and `of_da850_psc1_init()` call `of_davinci_psc_clk_init()` for DT providers/genpd.
- The exported init-data structures let the generic PSC platform driver acquire required parent clocks before invoking the appropriate init routine.

## Dependencies
- Depends on the generic PSC engine in `psc.c` and the public definitions in `psc.h`.
- Uses the parent clock names established by the DA850 PLL and CFGCHIP drivers, such as `pll0_sysclk2`, `async1`, and `async3`.

## Integration Points
- Binds PSC module IDs to real peripherals like MMC, UART, SPI, EMAC, LCDC, USB, SATA, and DSP.
- Supplies `clkdev` aliases for legacy non-DT consumers and genpd/of-clock data for DT consumers.
- Exports `da850_psc*_init_data` symbols that the generic PSC driver selects via OF match or platform ID tables.

## Risks
- Parent-name coupling across DaVinci files is strict; any mismatch prevents consumer clock lookup or PSC probe.
- Always-enabled and force/local-reset flags are hardware-policy decisions; changing them can break boot-critical blocks or reset semantics.
- Sparse PSC module numbering means callers must respect the declared `num_clks` bounds.

## Test/Build Signals
- Build validation comes from successful linkage against `psc.c` exported init-data symbols.
- Runtime signals include correct parent bulk-clock acquisition, successful clock alias lookup for legacy devices, and working reset support on modules flagged with `LPSC_LOCAL_RESET`.
