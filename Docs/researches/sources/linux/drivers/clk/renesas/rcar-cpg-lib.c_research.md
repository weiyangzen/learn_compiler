# Research: sources/linux/drivers/clk/renesas/rcar-cpg-lib.c

## Purpose
Provides reusable helpers for R-Car Gen3/Gen4 CPG implementations. The file centralizes synchronized register modification, suspend/resume register save-restore, and common clock constructors for SDH, SD, RPC, and RPCD2 clocks.

## Important APIs and Data Structures
- Global `cpg_lock` serializes read-modify-write access across shared CPG helper users.
- `cpg_reg_modify()` is the common locked RMW primitive used by higher-level CPG code.
- `struct cpg_simple_notifier` and `cpg_simple_notifier_register()` provide suspend/resume save-restore of a single register.
- `cpg_sdh_clk_register()` registers SDH clocks with a divider table that prefers datasheet-recommended encodings but tolerates broken firmware values.
- `cpg_sd_clk_register()` exposes a simpler SD divider.
- `cpg_rpc_clk_register()` and `cpg_rpcd2_clk_register()` build composite clocks that combine divider or fixed-factor behavior with a shared gate.

## Control Flow
- Suspend/resume notifiers save the backing register on `PM_EVENT_SUSPEND` and restore it on `PM_EVENT_RESUME`.
- SDH and RPC helpers allocate small state objects, register the clock, then attach a notifier when register contents must survive suspend/resume.
- RPC and RPCD2 clocks are composed from common-clock-framework subcomponents rather than custom `clk_ops`.

## Dependencies
- Linux common clock framework registration APIs.
- PM notifier infrastructure through `raw_notifier_head`.
- Shared users in `rcar-gen3-cpg.c` and `rcar-gen4-cpg.c`, which call these helpers directly.

## Integration Points
- Exported functions are declared in `rcar-cpg-lib.h` and consumed by other Renesas CPG sources in this subset.
- The SDH helper deliberately sanitizes non-recommended bootloader state by virtue of divider-table ordering.
- RPC and RPCD2 share one hardware register, so one notifier instance is intentionally responsible for preserving both settings.

## Risks
- `cpg_simple_notifier_register()` does not expose unregister flow here; consumers assume lifetime matches the CPG driver lifetime.
- Composite clock helpers allocate state manually and free only on registration failure, so later teardown relies on the clock framework/device lifetime.
- The permissive SDH readback support could mask firmware defects unless rate reporting is inspected carefully.

## Test and Build Signals
- Build signals are the exported helper symbols and the shared `cpg_lock`.
- Runtime checks should cover suspend/resume preservation of SDH/RPC register state and correct divider/gate behavior for composite clocks.
- The split between recommended and tolerated SDH encodings is a particularly useful validation target when boot firmware is known to vary.
