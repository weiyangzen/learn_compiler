# Research: sources/linux/drivers/remoteproc/rcar_rproc.c

## Purpose
`rcar_rproc.c` is a Renesas R-Car Gen3 CR7 remoteproc control driver. It maps reserved memory carveouts, loads ELF firmware, programs the remote boot address through the R-Car reset controller, and controls the processor reset line.

## Important APIs/Data Structures
`struct rcar_rproc` holds the reset control. `rcar_rproc_ops` implements `prepare`, `start`, `stop`, ELF `load`, `parse_fw`, `find_loaded_rsc_table`, `sanity_check`, and `get_boot_addr`. Memory entries use `rproc_mem_entry_init()` with custom `rcar_rproc_mem_alloc()` and `rcar_rproc_mem_release()` callbacks that `ioremap_wc()` and `iounmap()` reserved regions.

## Control Flow
Probe allocates a remoteproc named after the device node, gets an exclusive reset, enables runtime PM and powers the device, disables auto-boot, and registers the remoteproc. `prepare()` walks all memory-region entries until none remain, validates each physical start fits in 32 bits, uses physical address as device address, and registers carveouts. `parse_fw()` tries to load a resource table but treats absence as non-fatal. `start()` requires a nonzero ELF boot address, programs it with `rcar_rst_set_rproc_boot_addr()`, and deasserts reset. `stop()` asserts reset. Remove disables runtime PM.

## Dependencies
The driver depends on remoteproc core, ELF helpers from `remoteproc_internal.h`, OF reserved memory, runtime PM, reset controls, and Renesas `rcar_rst_set_rproc_boot_addr()`. Device tree must provide compatible `renesas,rcar-cr7`, reset, and memory-region entries.

## Integration Points
The driver integrates with remoteproc core through `devm_rproc_add()` and with the Renesas reset controller for boot-address programming. Reserved memory carveouts are added before ELF segment loading so firmware can be placed into R-Car address-identical memory.

## Risks
`rcar_rproc_prepare()` returns success when no more memory regions are found, so missing memory regions are indistinguishable from a normal end-of-list. Physical addresses above `U32_MAX` are rejected because device address is a 32-bit cast. In probe, if `pm_runtime_resume_and_get()` succeeds but later registration fails, the code disables runtime PM without an explicit runtime put. No auto-boot means userspace or another kernel path must start the remote.

## Test/Build Signals
Build should include Renesas reset controller support and remoteproc ELF helpers. Runtime signals include successful reset acquisition, runtime PM power-up, reserved carveout registration, ELF boot address extraction, boot address programming, reset deassert/assert, and successful handling of firmware without a resource table.
