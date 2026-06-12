# Research: sources/linux/drivers/clk/imx/clk-composite-93.c

## Purpose
Implements the i.MX93 composite slice model, adding readiness polling and access-control-aware read-only fallback for clock roots managed through the newer CCM/authentication register layout.

## Important APIs/Data Structures
The main constructor is `imx93_clk_composite_flags()`. It builds a mux and divider unconditionally, then either registers a read-only composite using `clk_mux_ro_ops`/`clk_divider_ro_ops` or a read-write composite using custom gate/mux/divider ops that wait for the hardware busy bit to clear.

## Control Flow
`imx93_clk_composite_wait_ready()` polls `STAT_OFFSET` until the busy bit drops. The constructor reads `AUTHEN_OFFSET` to decide whether the caller’s `domain_id` has non-secure whitelist access; if not, it creates a read-only composite, otherwise it allocates a gate and registers the full read-write composite with no-reparent rate changes.

## Dependencies
Depends on MMIO polling helpers, common clock framework composite registration, shared `imx_ccm_lock`, and external global state `mcore_booted` used by gate disable.

## Integration Points
Used by i.MX93 clock drivers for root slices that are partitioned by security/domain ownership. The access-control check is an integration point with the SoC’s trust-zone and domain whitelist hardware.

## Risks
Behavior changes at runtime based on authen bits, so a clock may silently become read-only if firmware config differs from expectations. Gate disable is skipped when `mcore_booted` is true, which avoids breaking the M-core but can leave Linux-visible state inconsistent with framework expectations.

## Test/Build Signals
Exported GPL symbol is the build signal. Runtime signals include successful busy polling, correct read-only fallback on restricted domains, and absence of `busy timeout` errors.
