# Research: sources/linux/drivers/pmdomain/sunxi/sun50i-h6-prcm-ppu.c

## Purpose
This driver exposes the small Allwinner H6/H616 PRCM power rail control block as Linux generic power domains. It handles rails such as AVCC/CPUS/GPU on H6 and PLL/ANA/GPU on H616, while leaving the rest of PRCM clock/reset functionality to other drivers.

## Important APIs/data structures
- `struct sun50i_h6_ppu_pd` wraps `struct generic_pm_domain`, the MMIO register pointer, gate mask, and active-low/active-high polarity state.
- `struct sun50i_h6_ppu_desc` describes each domain name, PRCM-relative offset, bit mask, and flags.
- `struct sun50i_h6_ppu_data` selects a descriptor array for the matched SoC.
- `FLAG_PPU_ALWAYS_ON` maps a domain to `GENPD_FLAG_ALWAYS_ON`; `FLAG_PPU_NEGATED` inverts the meaning of the gate bit.
- `sun50i_h6_ppu_pd_power_on()` and `sun50i_h6_ppu_pd_power_off()` are the genpd callbacks.

## Control flow
`sun50i_h6_ppu_probe()` gets SoC data from the OF match table, allocates domain wrappers and a `genpd_onecell_data`, maps the platform resource, then iterates over every descriptor. For each domain it fills the genpd callbacks/name/flags, adjusts the MMIO address by subtracting `PD_H6_PPU_OFFSET`, initializes the PM domain with `pm_genpd_init()`, and records it in the onecell array. If all domains initialize, it registers the provider with `of_genpd_add_provider_onecell()`; failures unwind already-created domains with `pm_genpd_remove()`.

## Dependencies
The file depends on the platform bus, OF match data, MMIO accessors, and the generic PM domain framework. It expects devicetree compatibles `allwinner,sun50i-h6-prcm-ppu` or `allwinner,sun50i-h616-prcm-ppu` and a mapped register resource. The hardware offsets assume this driver is bound to the PPU subrange inside PRCM rather than the PRCM base.

## Integration points
Consumers bind through the OF genpd provider and use domain indexes matching the descriptor order. The platform driver is module-registered and suppresses bind attributes because active power domains cannot be safely removed while consumers exist. It coexists with separate PRCM clock/reset drivers over adjacent parts of the PRCM register frame.

## Risks
Incorrect polarity or descriptor ordering can turn rails off when consumers expect them on. Register offsets are intentionally PRCM-relative, so changing the resource base convention without updating `PD_H6_PPU_OFFSET` would target the wrong registers. The set-power helper performs a read/modify/write without polling for hardware completion, so it assumes these PRCM bits settle synchronously enough for genpd use.

## Test/build signals
A useful build signal is successful compilation with the Sunxi pmdomain object enabled by the surrounding Kconfig/Makefile. Runtime signals are successful probe, onecell provider registration, consumers resolving the expected domain indexes, and stable GPU/rail behavior across power on/off transitions. Probe failure paths should log failed domain/provider creation and leave no partially registered genpds.
