# Research: sources/linux/drivers/clk/ingenic/tcu.c

## Purpose
This file implements the Ingenic Timer/Counter Unit clock provider for multiple JZ47xx-family SoCs. It turns timer channels, the watchdog timer, and optionally the OST into common-clock objects backed by TCU register programming, including parent selection, prescaler programming, gate control, and a small PM hook for the shared TCU bus clock.

## Important APIs and data structures
- `struct ingenic_tcu` holds SoC capabilities, regmap access, the optional upstream `tcu` bus clock, and the exported `clk_hw_onecell_data`.
- `struct ingenic_tcu_clk_info` describes each TCU channel’s gate bit and TCSR register.
- `ingenic_tcu_clk_ops` provides enable/disable, parent get/set, recalc/determine/set rate.
- `ingenic_soc_info` differentiates SoCs by number of timer channels, OST presence, and whether a separate TCU bus clock exists.
- `ingenic_tcu_probe()` is the main setup path; `ingenic_tcu_init()` is the DT entry point via `CLK_OF_DECLARE_DRIVER`.

## Control flow
- On matching a TCU compatible, `ingenic_tcu_probe()` converts the device node to a regmap, optionally acquires/enables the upstream `tcu` clock, allocates a onecell container, and registers per-channel clocks.
- Each registered clock defaults to `EXT` as parent except the watchdog clock, which defaults to `RTC` for slower maximum timeouts.
- Parent changes and prescaler writes temporarily ungate the channel registers if needed, because TCU manuals require the stop bit to be clear before accessing channel control.
- After registration the driver exposes an OF `clk_hw` provider and stores the global pointer used by PM callbacks to disable/re-enable the shared TCU bus clock across suspend.

## Dependencies
- Common clock framework, regmap, syscon, and Ingenic TCU register definitions from `linux/mfd/ingenic-tcu.h`.
- DT binding IDs from `dt-bindings/clock/ingenic,tcu.h`.
- Optional upstream CGU-provided `tcu` clock.

## Integration points
- Supports compatibles `ingenic,jz4740-tcu`, `ingenic,jz4725b-tcu`, `ingenic,jz4760-tcu`, `ingenic,jz4770-tcu`, and `ingenic,x1000-tcu`.
- Provides timer-channel clocks to downstream timer, watchdog, and OST consumers through `of_clk_add_hw_provider()`.
- Works alongside the main CGU drivers but is configured independently.

## Risks
- The driver uses a single global `ingenic_tcu` pointer for PM callbacks, so it assumes only one TCU provider instance matters system-wide.
- Some old DTs may omit the `tcu` parent clock; the X1000 path tolerates that with a warning, but other SoCs treat it as fatal.
- The channel-register access rule is handled carefully, but any future direct register access path that bypasses `ingenic_tcu_enable_regs()` could break hardware expectations.

## Test/build signals
- Build signal is correct integration with regmap/syscon and the TCU binding header.
- Runtime signal is successful registration of timer, watchdog, and optional OST clocks, plus working parent and prescaler updates.
- Suspend/resume testing should confirm that the optional upstream TCU bus clock is re-enabled properly and timer consumers remain functional.
