# Research: sources/linux/arch/arm/mach-omap1/reset.c

## Purpose
Provides OMAP1 restart handling and standardized decoding of the previous reset source.

## Important APIs/data structures
- `omap1_restart(enum reboot_mode mode, const char *cmd)`: triggers SoC reset, with a 5912-specific DPLL workaround.
- `omap1_get_reset_sources()`: returns normalized reset-source bits used by higher-level watchdog/reset reporting.
- Local bit-shift definitions for `ARM_SYSST` and generic source IDs.

## Control flow
`omap1_restart()` checks for the OMAP5912 erratum, adjusts `DPLL_CTL` if needed, optionally writes an intermediate reset value, then writes `1` to `ARM_RSTCT1` to reset the chip. `omap1_get_reset_sources()` reads `ARM_SYSST`, maps SoC-specific source bits to generic identifiers, and returns the composite bitmask.

## Dependencies
Uses low-level MMIO helpers, OMAP hardware register definitions, and reboot framework declarations. CPU detection and register constants come from local OMAP headers.

## Integration points
Acts as the architecture restart hook and as a provider of reset-source information for watchdog or reset-controller consumers expecting a normalized format.

## Risks
The restart path is extremely hardware-specific and depends on a documented erratum workaround for one chip variant. A wrong register write here can leave the system hung rather than rebooted. Reset-source interpretation also depends on register semantics remaining accurate for supported parts.

## Test/build signals
There are no built-in tests. Build success depends on the common OMAP restart integration wiring. Runtime signals are whether reboot works reliably and whether reported reset-source bits match expected scenarios such as POR, external reset, or watchdog reset.
