# Research: sources/linux/drivers/pmdomain/renesas/rcar-sysc.c

## Purpose
This is the shared Renesas R-Car/RZ System Controller power-domain provider. It turns SoC-specific `rcar_sysc_info` tables into generic PM domains and drives SYSC power-on/power-off register sequences for controllable hardware islands.

## Important APIs/Data Structures
`struct rcar_sysc_pd` embeds `generic_pm_domain` and stores the SYSC channel offset, channel bit, interrupt bit, flags, and name. `struct rcar_pm_domains` contains the onecell provider data and a fixed domain pointer array. Important functions include `rcar_sysc_power()`, `rcar_sysc_pd_setup()`, `rcar_sysc_pd_init()`, `rcar_sysc_pd_init_provider()`, and optional R-Car H1 CPU power helpers under `CONFIG_ARCH_R8A7779`.

## Control Flow
`early_initcall(rcar_sysc_pd_init)` finds a matching SYSC node, runs optional SoC init, maps registers, stores external mask settings, allocates onecell data, creates a genpd for every area, powers on controllable domains found off at boot, and adds subdomain links. `postcore_initcall(rcar_sysc_pd_init_provider)` then registers the onecell provider. Runtime power changes take a spinlock, optionally mask external requests, enable and mask the SYSC interrupt source, clear status, issue PWRON/PWROFF commands until accepted, wait for completion in `SYSCISR`, clear the interrupt, and unmask external requests.

## Dependencies
The driver depends on OF address mapping, generic PM domains, Renesas CPG MSTP/MSSR attach helpers, `simple_qos_governor`, polling helpers, spinlocks, and SoC descriptor symbols guarded by `CONFIG_SYSC_*`.

## Integration Points
SoC files provide the topology; device-tree compatible strings select the descriptor; device consumers use the registered onecell provider. Non-CPU domains attach clock-domain helpers so device runtime PM can coordinate clocks with genpd. R-Car H1 CPU helpers integrate with architecture-specific CPU power code.

## Risks
Register sequencing is timing-sensitive and uses atomic polling under a spinlock. Incorrect external mask values can block or allow competing hardware requests. Parent-domain array indices rely on dt-binding IDs; a bad index can corrupt hierarchy. CPU and no-control domains must remain always-on or be handled by SMP/PSCI paths outside this driver.

## Test/Build Signals
Build with the relevant `CONFIG_SYSC_R8A*` and `CONFIG_SYSC_RCAR`. Runtime signals include successful early mapping, no `Cannot map regs` or subdomain warnings, provider registration at postcore init, and successful device probe for consumers with `power-domains` references.
