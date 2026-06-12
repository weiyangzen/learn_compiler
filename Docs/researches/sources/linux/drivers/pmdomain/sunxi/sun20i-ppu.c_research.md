# Research: sources/linux/drivers/pmdomain/sunxi/sun20i-ppu.c

## Purpose
This driver exposes Allwinner D1/V853/A523 PPU power islands as generic PM domains. It maps a repeated per-domain register block, issues ON/OFF commands, and waits for controller state completion.

## Important APIs/Data Structures
`struct sun20i_ppu_desc` stores domain names and count for a compatible. `struct sun20i_ppu_pd` wraps `generic_pm_domain` with the per-domain MMIO base. Key helpers are `sun20i_ppu_pd_is_on()`, `sun20i_ppu_pd_set_power()`, and the genpd callbacks `sun20i_ppu_pd_power_on/off()`.

## Control Flow
Probe selects a descriptor, allocates domain and onecell arrays, maps the controller, enables its clock, deasserts reset, then iterates each domain. Each domain receives a base offset of `PD_REGS_SIZE * index`, power callbacks, and initial state from `PD_STATUS_REG`; successfully initialized domains are placed in the onecell provider. Runtime transitions wait for the controller not busy, write `PD_COMMAND_REG` with ON or OFF state, poll for matching `PD_STATUS_STATE` plus completion, and clear the completion flag.

## Dependencies
The driver depends on platform MMIO, a clock, an exclusive reset control, generic PM domains, OF match data, bitfield helpers, and the PPU register layout shared by the supported compatibles.

## Integration Points
Compatible strings are `allwinner,sun20i-d1-ppu`, `allwinner,sun8i-v853-ppu`, and `allwinner,sun55i-a523-ppu`. Consumers reference the onecell provider by index, matching descriptor names such as CPU, VE, DSP, RISCV, NPU, AUDIO, and SRAM.

## Risks
The call to `pm_genpd_init()` passes `sun20i_ppu_pd_is_on(pd)` as the powered-off argument, so initial-state polarity deserves close review against genpd expectations. Per-domain register stride and descriptor ordering must match hardware bindings. A timeout during busy or completion polling returns failure but partially initialized providers may still omit only failed domains.

## Test/Build Signals
Build with `CONFIG_SUN20I_PPU`. Runtime signs include successful clock enable and reset deassertion, no `Failed to add` or provider warnings, and reliable power transitions for display/video/auxiliary domains without timeout returns.
