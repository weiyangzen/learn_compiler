# Research: sources/linux/arch/arm/mach-omap2/am33xx-restart.c

## Purpose
Implements AM33xx system restart, including a workaround for advisory 1.0.36 involving EMU pins before reset.

## Important APIs/data structures
- `am33xx_advisory_1_0_36()`: switches EMU0/EMU1 pads back to EMU mode and delays for pull-ups to settle.
- `am33xx_restart(enum reboot_mode mode, const char *cmd)`: stores reboot mode and triggers PRM reset.

## Control flow
On restart, the file first executes the advisory workaround: read pad mux registers, return early if both are already in EMU mode, otherwise clear mode bits and delay 5 ms. `am33xx_restart()` then stores `mode` in `prm_reboot_mode` and calls `omap_prm_reset_system()`.

## Dependencies
Depends on AM33xx pinctrl register definitions, OMAP control-module accessors, PRM reset helpers, and reboot framework types.

## Integration points
Used as the machine restart hook for AM33xx DT machines in `board-generic.c`. The stored reboot mode is consumed by PRM reset handling outside this file.

## Risks
The workaround acknowledges that GPIO state cannot be fully overridden here, only muxed back to EMU input mode. If the advisory is misunderstood or omitted, reboot can fail on affected boards. The `cmd` argument is ignored, so there is no reboot-mode differentiation beyond `enum reboot_mode`.

## Test/build signals
Build is straightforward under `CONFIG_SOC_AM33XX`. Runtime evidence is reliable reboot behavior on systems that may have previously driven EMU pins low, plus correct propagation of warm/cold reboot intent through PRM state.
