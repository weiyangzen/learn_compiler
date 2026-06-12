# Research: sources/linux/drivers/pmdomain/sunxi/sun55i-pck600.c

## Purpose
This driver implements Allwinner PCK-600-like power domain control for newer Sunxi SoCs such as sun55i A523 and sun60i A733. It programs per-domain PPU policy/status registers and delay-control registers, then publishes the domains through the generic PM domain framework.

## Important APIs/data structures
- `struct sunxi_pck600_desc` captures SoC-specific domain names, domain count, delay register offsets/values, and whether the block has a reset control.
- `struct sunxi_pck600_pd` wraps each `generic_pm_domain` with a controller pointer and per-domain MMIO base.
- `struct sunxi_pck600` owns the device, onecell provider data, and a flexible array of domains.
- `sunxi_pck600_pd_set_power()` writes `PPU_PWPR`, polls `PPU_PWSR`, and reports failed transitions.
- `sunxi_pck600_pd_setup()` programs device and logic delay registers before domain registration.

## Control flow
`sunxi_pck600_probe()` selects match data, allocates the controller plus domain array, maps MMIO, optionally obtains a released reset control for SoCs that have reset/clock wiring, and enables the input clock with `devm_clk_get_enabled()`. It then sets up each domain at `base + PPU_REG_SIZE * index`, writes delay configuration, initializes the genpd as initially on, and stores it in the onecell array. Finally it registers the provider with `of_genpd_add_provider_onecell()` and unwinds initialized domains on failure.

## Dependencies
The code depends on OF match data, platform MMIO resources, clocks, optional reset controls, Linux genpd, bitfield helpers, and `readl_poll_timeout_atomic()`. The SoC description must match the hardware layout because domain bases are spaced by `PPU_REG_SIZE` and delay offsets are written unconditionally.

## Integration points
Devicetree compatibles `allwinner,sun55i-a523-pck-600` and `allwinner,sun60i-a733-pck-600` select the descriptor. Devices consume the exported domains through the OF onecell provider. The driver uses `GENPD` power callbacks to issue PPU mode requests and suppresses bind attributes to avoid removal while domains may be in use.

## Risks
Wrong delay values or domain-name ordering can cause hardware sequencing failures or mismatched power-domain indexes. Polling is atomic and uses a fixed 10 ms timeout, so slow hardware or clock/reset misconfiguration surfaces as power transition errors. `desc->has_rst_clk` only obtains a released reset control and does not explicitly assert/deassert it, so the reset provider state must already be suitable.

## Test/build signals
Build coverage should include the Sunxi pmdomain configuration that compiles this file. Runtime signals include clock acquisition, provider registration, and successful `PPU_PWSR` transitions when consumers runtime-suspend/resume. Error logs from `failed to turn domain` or `failed to initialize power domain` are direct regression indicators.
