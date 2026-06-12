# Research: sources/linux/drivers/clk/davinci/psc.c

## Purpose
This file implements the generic DaVinci PSC clock controller layer. It models each LPSC module as a gate-like clock, drives PSC power-domain state transitions, exposes generic PM domains and reset-controller hooks, and supports both legacy `clkdev` and DT/of-genpd publication.

## Important APIs/Data Structures
- `struct davinci_lpsc_clk` contains the CCF clock, genpd object, regmap, module ID, power-domain ID, and quirk flags.
- `struct davinci_psc_data` packages onecell clock data, onecell PM-domain data, and a reset controller.
- Public entry points are `davinci_psc_register_clocks()` and `of_davinci_psc_clk_init()`.
- Internal helpers `davinci_lpsc_config()`, `davinci_lpsc_clk_register()`, and `__davinci_psc_register_clocks()` implement most of the logic.

## Control Flow
- Enabling or disabling an LPSC clock calls `davinci_lpsc_config()`, which updates `MDCTL`, powers domains if needed, kicks `PTCMD`, and polls `PTSTAT`/`MDSTAT` to completion.
- Registration builds a sparse onecell clock array and corresponding genpd array, creating one clock per `davinci_lpsc_clk_info` record.
- Legacy registration additionally iterates clkdev alias tables and calls `clk_register_clkdev()` for each `(con_id, dev_id)` pair.
- DT registration publishes both an OF clock provider and an OF genpd provider; if a device node exists, a reset controller is also registered.

## Dependencies
- Depends on common clock APIs, PM clock and genpd infrastructure, regmap MMIO wrapping, OF helpers, and reset-controller support.
- Consumes topology/init-data tables from platform-specific files such as `psc-da850.c`.

## Integration Points
- Bridges PSC-controlled modules into three kernel subsystems at once: CCF clocks, generic power domains, and reset controls.
- Uses `clk_get_sys(best_dev_name(...), clk_hw_get_name(...))` to tie PM-domain attach/detach to the same clock namespace that clkdev aliases expose.
- The generic platform driver selects SoC-specific init data from OF match data or platform ID tables and `postcore_initcall()` places it after parent clocks.

## Risks
- State transition polling has no explicit timeout in the `regmap_read_poll_timeout(..., 0, 0)` calls shown here, so stuck hardware can hang the path.
- The `best_dev_name()` heuristic depends on DT compatible strings fitting clkdev naming constraints.
- Partial registration tolerates individual clock failures, which improves survivability but can leave sparse, partially functional PSC domains.

## Test/Build Signals
- Build-time validation includes reset-controller linkage and successful compilation against PM/genpd infrastructure.
- Runtime signals include successful probe after `devm_clk_bulk_get()` of parents, correct enable/disable transitions, functioning genpd attach, and reset phandle translation for local-reset-capable modules.
