# Research: sources/linux/drivers/clk/renesas/r8a7795-cpg-mssr.c

## Purpose
- Implements the flagship Gen3 `r8a7795` CPG/MSSR description used by the common Renesas clock framework.
- Defines the SoC's core clock tree, large module inventory, critical-module list, PLL-mode table, and a hardware-revision guard.

## Important APIs/Data Structures
- `r8a7795_core_clks[]` describes PLL0-PLL4, S0-S3 buses, SDHI domains, RPC/RPCD2, serial/audio-derived clocks, HDMI/CANFD/MSO sources, and the `r` oscillator path.
- `r8a7795_mod_clks[]` is a broad module table spanning graphics, media, storage, interconnect, serial, audio, and accelerator blocks.
- `r8a7795_crit_mod_clks[]` marks the critical subset required for safe platform operation.
- `cpg_pll_configs[]` stores 16 possible Gen3 PLL layouts indexed by mode bits 14, 13, 19, and 17.
- `r8a7795_denylist[]` is a `struct soc_device_attribute` array that blocks unsupported ES1 silicon.
- `r8a7795_cpg_mssr_info` is the exported metadata object.

## Control Flow
- Probe enters `r8a7795_cpg_mssr_init()`, which first checks `soc_device_match(r8a7795_denylist)`.
- If the chip is an `ES1.*` revision, the driver calls `panic()` to force synchronization between supported silicon and clock definitions.
- For supported chips, the function reads mode pins, decodes the PLL configuration, rejects prohibited strap combinations when `extal_div == 0`, and then calls `rcar_gen3_cpg_init()`.
- The common Gen3 registration path consumes `r8a7795_cpg_mssr_info` to instantiate clocks and module gates.

## Dependencies
- Uses `linux/sys_soc.h` in addition to the usual `renesas-cpg-mssr.h`, `rcar-gen3-cpg.h`, and `rcar-rst.h`.
- Exports the DT clock namespace defined in `dt-bindings/clock/r8a7795-cpg-mssr.h`.

## Integration Points
- This file is the SoC-local backend behind `r8a7795` DT clock IDs and module gating.
- The denylist ties the clock driver to the SoC revision framework, making platform revision detection part of probe semantics.
- The large module table integrates with many downstream drivers, so it is a central dependency for board bring-up.

## Risks
- The explicit `panic()` on unsupported early silicon is intentional but severe; if the denylist is wrong, systems fail hard at boot.
- Because many later SoC files are derived from this one, subtle errors here can propagate through copy-based maintenance.
- Any mistake in the 16-entry PLL matrix or in one of the many module assignments can affect broad parts of the platform.

## Test/Build Signals
- Build signal is successful compilation with `linux/sys_soc.h` support and the Gen3 helper API.
- Runtime signals are: unsupported ES1 parts panic early by design, supported parts avoid prohibited-setting errors, and the clock provider registers cleanly.
- Effective validation requires booting supported `r8a7795` boards and observing successful media, storage, networking, and serial-device initialization.
