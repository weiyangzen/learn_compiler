# Research: sources/linux/drivers/pmdomain/renesas/rcar-gen4-sysc.c

## Purpose
This file implements the shared generic PM-domain provider for Renesas R-Car Gen4 System Controller hardware. It uses PDR-numbered power domains rather than the older channel-offset/bit model.

## Important APIs/Data Structures
`struct rcar_gen4_sysc_pd` embeds `generic_pm_domain` and stores a PDR index, flags, and name. `struct rcar_gen4_pm_domains` holds onecell data and a fixed array indexed by PDR IDs. Core routines are `rcar_gen4_sysc_power()`, `rcar_gen4_sysc_pwr_on_off()`, `clear_irq_flags()`, `rcar_gen4_sysc_pd_setup()`, and `rcar_gen4_sysc_pd_init()`.

## Control Flow
At `postcore_initcall`, the driver finds a matching Gen4 SYSC node, maps the register block, allocates provider data, iterates SoC areas, initializes genpd instances, powers on controllable domains that are off, adds parent-child links, and registers the onecell provider. Runtime power transitions lock the SYSC, compute interrupt register and bit index from the PDR, enable and mask the interrupt, clear pending flags, issue ON/OFF commands with retry on PDRESR error, wait for completion, clear the interrupt again, and release the lock.

## Dependencies
Dependencies include OF matching/address mapping, generic PM domains, Renesas CPG MSSR attach helpers, polling helpers, spinlocks, and SoC-specific Gen4 table symbols guarded by `CONFIG_SYSC_R8A779A0/F0/G0/H0`.

## Integration Points
The driver consumes `rcar_gen4_sysc_info` tables and exposes a onecell provider indexed by PDR ID. Non-CPU and non-SCU domains use `GENPD_FLAG_PM_CLK` and CPG MSSR attach/detach callbacks so device runtime PM coordinates clocks with domain state.

## Risks
The interrupt/status registers group 32 PDRs per register, so off-by-one PDR IDs or wrong bit math will wait on the wrong completion bit. Domains flagged CPU, SCU, or no-control are intentionally not touched; incorrect flags may power-cycle CPU-related hardware unsafely.

## Test/Build Signals
Build with Gen4 SYSC symbols and test boot on matching device trees. Good runtime signs are successful provider registration, absence of `Can not clear IRQ flags` and subdomain warnings, and successful power cycling of non-always-on device domains.
