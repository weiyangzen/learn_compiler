# Research: sources/linux/drivers/clk/keystone/gate.c

## Purpose
This file implements the classic Keystone PSC gate clock driver. It exposes clock gates backed by the TI Power and Sleep Controller, translating common clock enable/disable requests into PSC state transitions for individual modules inside power domains.

## Important APIs and data structures
- `struct clk_psc_data` stores the control register base, domain register base, and domain ID for one PSC-controlled module.
- `struct clk_psc` wraps `clk_hw`, the PSC data, and an optional lock.
- `psc_config()` performs the actual module/domain transition sequencing using `MDCTL`, `PDCTL`, `PTCMD`, `PTSTAT`, and `MDSTAT`.
- `clk_psc_ops` provides `enable`, `disable`, and `is_enabled`.
- `of_psc_clk_init()` parses DT resources and registers a clock for one PSC node.

## Control flow
- `CLK_OF_DECLARE` binds `ti,keystone,psc-clock` to `of_keystone_psc_clk_init()`.
- DT init maps the `control` and `domain` register resources, reads `domain-id`, learns the parent clock name, and registers a PSC-backed clock.
- At runtime, `keystone_clk_enable()` and `keystone_clk_disable()` optionally take the shared spinlock and call `psc_config()` with `PSC_STATE_ENABLE` or `PSC_STATE_DISABLE`.
- `psc_config()` updates the module state, ensures the power domain is activated if necessary, triggers the transition, and busy-waits for both the transition bit and resulting module state.

## Dependencies
- Common clock framework, OF resource mapping, MMIO access, and module support.
- Hardware PSC register layout and semantics specific to Keystone devices.

## Integration points
- Compatible string: `ti,keystone,psc-clock`.
- The first domain with `domain-id == 0` seeds the global `domain_transition_base` used for all transition commands/status checks.
- Registered clocks are exported through `of_clk_add_provider()`.

## Risks
- Transition waiting is a raw busy loop with countdown limits and no explicit error return, so timeout conditions degrade into potentially stale hardware state rather than clean failure reporting.
- The global `domain_transition_base` assumes a stable relationship between domains and the shared transition registers.
- Parent clock absence is treated as fatal during init, which is correct but sensitive to DT quality.

## Test/build signals
- Build signal is successful OF/MMIO integration under `COMMON_CLK_KEYSTONE`.
- Runtime signal is correct PSC module on/off behavior and accurate `is_enabled()` reporting via `MDSTAT_MCKOUT`.
- Power-domain transition validation is especially important because this driver’s correctness is more about sequencing than about rate calculations.
