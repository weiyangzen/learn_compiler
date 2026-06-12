# Research: sources/linux/drivers/clk/stm32/clk-stm32mp25.c

## Purpose
This file is the STM32MP25 RCC clock/reset provider built on `clk-stm32-core`. It extends the MP21 pattern with a larger clock tree, extra display/USB/video resources, and a probe-time firewall handle that is reused for security checks on RIF-managed clocks.

## Important APIs/data structures
- Parent-selection arrays for ADC, USB PHY, DSI/LVDS PHY, DTS, and MCO clocks using `struct clk_parent_data`.
- `stm32mp25_muxes[]` and `stm32mp25_gates[]`: register descriptors for the generic mux/gate/composite ops.
- Large collections of static `clk_stm32_gate` and `clk_stm32_composite` objects for bus clocks, kernel clocks, display paths, USB3/PCIe PHY, GPU, Ethernet switch, and video blocks.
- Static `struct stm32_firewall firewall`: cached probe-time firewall object.
- `stm32_rcc_get_access(...)`: same RCC access-control helper pattern as MP21.
- `stm32mp25_check_security(...)`: selects between RCC access checks and `stm32_firewall_grant_access_by_id`; unlike MP21, `-ENODEV` from the firewall layer is treated as access granted.
- `stm32mp25_clock_cfg[]`: registration manifest for all exposed clocks.
- `stm32mp25_reset_cfg[]`: explicit reset-line table covering timers, serial blocks, media engines, USB, PCIe, and crypto engines.
- `stm32mp25_data`: SoC descriptor consumed by `stm32_rcc_init`.

## Control flow
`stm32mp25_rcc_clocks_probe` maps the RCC registers, obtains the firewall description once with `stm32_firewall_get_firewall(dev->of_node, &firewall, 1)`, and then calls `stm32_rcc_init`. Generic initialization registers resets and clocks from the static SoC tables.

When a clock has a non-`SECF_NONE` security id, `stm32mp25_check_security` enforces access policy. Plain ids go through the RCC-local CID/semaphore logic in `stm32_rcc_get_access`. RIF-tagged ids call `stm32_firewall_grant_access_by_id(&firewall, ...)`; if the platform lacks a firewall device and the helper returns `-ENODEV`, the driver assumes the clock is accessible and continues registration. This makes the same image usable on platforms where the firewall block is absent or abstracted away.

The actual clock behavior is delegated to the generic core: bus gates, muxed composites, and explicit reset lines all use shared infrastructure. A notable integration detail is `dsiblane_src[]`, which uses a live `clk_hw` pointer (`&ck_ker_ltdc.hw`) as one parent, so the display pipeline is modeled partly through inter-clock object references rather than by index-only parent ids.

## Dependencies
- Shared STM32 clock/reset core via `clk-stm32-core.h` and `reset-stm32.h`.
- MP25-specific register definitions from `stm32mp25_rcc.h`.
- DT bindings from `<dt-bindings/clock/st,stm32mp25-rcc.h>` and `<dt-bindings/reset/st,stm32mp25-rcc.h>`.
- STM32 firewall support from `<linux/bus/stm32_firewall_device.h>`.
- Linux CCF, MMIO, and platform-driver support.

## Integration points
- Exposes the MP25 clock and reset providers through `stm32_rcc_init`.
- Uses a probe-cached firewall object to authorize RIF-protected clocks later during registration.
- Implements DT binding ids for a wide peripheral set including GPU, display, Ethernet switch, USB3/PCIe PHY, and video engines.
- Shares the generic reset implementation by passing the explicit `stm32mp25_reset_cfg[]` table.

## Risks
- The `CK_MCO2` config uses `MP25_RIF_RCC_MCO1` as its security id in the visible table tail; if intentional it means both outputs share one access policy, and if accidental it is a subtle copy/paste bug.
- Treating firewall `-ENODEV` as success is pragmatic but could mask misdescribed hardware or missing security plumbing.
- This file’s breadth increases maintenance risk: many static ids, parents, and reset mappings must stay synchronized with DT bindings and RCC header macros.
- Live parent references like `dsiblane_src[]` depend on declaration order and object lifetime remaining stable.

## Test/build signals
- Strong build-time validation from the heavy use of DT binding constants and register macros.
- Probe validates RCC mapping plus successful firewall acquisition before any provider registration occurs.
- Runtime coverage requires display, Ethernet switch, GPU, USB, and media drivers to request their clocks and resets; otherwise much of the static topology remains only compile-validated.
