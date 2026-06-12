# Research: sources/linux/drivers/clk/renesas/r9a06g032-clocks.c

## Purpose
Implements the full R9A06G032 system-controller clock driver instead of just declaring tables. The file defines the clock topology, custom gate/divider behaviors, UART dual-source handling, a generic PM domain for managed module clocks, a reboot hook, and an exported DMAMUX helper.

## Important APIs and Data Structures
- `struct regbit` compresses a register offset and bit position into a 16-bit descriptor used across gate/reset/selector operations.
- `struct r9a06g032_clkdesc` is the master clock description entry. It selects one of four behaviors: gate, fixed-factor, divider, or UART-specific dual-gate/bitselect.
- `struct r9a06g032_priv` owns the mapped register base, onecell clock data, and the spinlock that serializes register updates.
- `r9a06g032_sysctrl_set_dmamux()` is an exported symbol that other drivers can call once probe has published `sysctrl_priv`.
- Custom clock providers are implemented by `r9a06g032_register_gate()`, `r9a06g032_register_div()`, `r9a06g032_register_bitsel()`, and `r9a06g032_register_dualgate()`.

## Control Flow
- Probe allocates `r9a06g032_priv`, maps the sysctrl register block, fetches the external `mclk`, configures USB host/device mode, clears reset state, and installs a restart handler.
- It then walks `r9a06g032_clocks[]` in index order and registers each clock according to `desc->type`.
- Gates use `r9a06g032_clk_gate_set()` which performs a hardware-specific sequence: assert gate, deassert reset, wait 5 us, then update ready/master-idle bits.
- Dividers recalculate directly from the backing register and clamp requested rates with `r9a06g032_div_clamp_div()`. UART and `DIV_P2_PG` are intentionally treated as effectively fixed during `determine_rate()`.
- UART source switching is split across two providers: the bitselect clock changes a shared selector bit, while each dual-gate clock enables only the gate that matches the selected parent and disables the other one.
- After registration, the driver exposes the onecell provider, creates a PM domain that auto-attaches managed module clocks, stores `sysctrl_priv`, and populates child devices.

## Dependencies
- Linux common clock framework APIs such as `clk_register()`, `clk_register_fixed_factor()`, and custom `clk_ops`.
- OF helpers for clock provider registration and child population.
- PM domain and `pm_clk_*` helpers for automatic clock management of attached devices.
- Sys-off/reboot support for the restart handler.
- Local policy is embedded in `r9a06g032_clocks[]`; there is no dependency on a generic Renesas CPG helper in this file.

## Integration Points
- Device tree match: `compatible = "renesas,r9a06g032-sysctrl"`.
- Exposes clocks through `of_clk_add_provider()` with `clk_onecell_data`.
- Exports `r9a06g032_sysctrl_set_dmamux()` for external users of the DMAMUX register.
- Publishes an always-on generic PM domain whose attach path scans device `clocks` properties and only auto-manages entries marked `managed` in `r9a06g032_clocks[]`.
- Child sysctrl subdevices are instantiated by `of_platform_populate()`.

## Risks
- Registration order is significant because parent names are fetched from previously registered clocks; malformed table ordering would break lookup.
- Divider `set_rate()` writes bit 31 as a latch trigger but does not poll for completion, which may hide hardware timing issues.
- The UART divider special case deliberately ignores requested rates; callers expecting true rate control may be misled.
- `sysctrl_priv` is global state. Early users see `-EPROBE_DEFER`, but misuse after unbind would be fragile if teardown behavior changed.
- The bitselect path hardcodes the second parent name as `"clk_pll_usb"`, so naming drift elsewhere would break that mux.

## Test and Build Signals
- Strong build-time signal comes from the large static `r9a06g032_clocks[]` table, `subsys_initcall()`, and the exported symbol.
- Probe exercises multiple subsystems: OF mapping, restart handler registration, PM domains, and child population.
- Runtime validation should focus on gate enable/reset sequencing, UART source switching, managed-clock attachment, and restart behavior.
- The file has no self-tests; confidence depends on successful platform boot and peripheral access after clock transitions.
