# Research: sources/linux/drivers/remoteproc/meson_mx_ao_arc.c

## Purpose
This file implements remoteproc support for the always-on ARC core in Amlogic Meson MX-family SoCs. It allocates SRAM from a gen_pool, configures AO remap/security registers, resets and starts the ARC core, and lets remoteproc load ELF segments into the SRAM region.

## Important APIs/data structures
`struct meson_mx_ao_arc_rproc_priv` stores remap and CPU register bases, allocated SRAM virtual and physical addresses, SRAM size and pool, reset control, ARC peripheral clock, and SECBUS2 regmap. Register macros define the AO remap, CPU control/status, and secure-bus address fields needed to expose SRAM to the ARC core.

## Control flow
Probe reads an optional firmware name, allocates an rproc, gets the SRAM gen_pool, allocates all available SRAM, validates usable address bits, gets the SECBUS2 regmap, maps `remap` and `cpu` resources, obtains reset and clock, then registers the rproc. Start enables the clock, programs ARM and media CPU remap registers, updates secure-bus SRAM bits, pulses reset, translates the SRAM address for AO_CPU_CNTL, and sets run bits. Stop writes halt and disables the clock. `da_to_va` maps ARC addresses directly into the SRAM allocation because the ARC view starts at address zero.

## Dependencies
The driver depends on remoteproc ELF helpers, genalloc SRAM pools, reset, clock, regmap/syscon, platform I/O resources, and DT properties including `sram`, `amlogic,secbus2`, `remap`, and `cpu`.

## Integration points
Remoteproc callbacks include start, stop, da_to_va, ELF boot-address extraction, segment loading, and sanity checking. Device tree matches `amlogic,meson8-ao-arc` and `amlogic,meson8b-ao-arc`. Removal unregisters the rproc and frees the gen_pool allocation.

## Risks
The driver allocates the entire available SRAM pool, which can conflict with assumptions if other users expect shared SRAM. SRAM physical address bits are constrained by hardware remap fields, so invalid placement fails probe. Several register settings are based on observed vendor behavior, including the AO_CPU_CNTL address offset and unknown bit. There is no interrupt or crash-reporting path here.

## Test/build signals
Build with Meson platform, SRAM gen_pool, reset, clock, syscon, and remoteproc enabled. Runtime signals are successful SRAM allocation and address validation, valid SECBUS2/regmap lookup, clock enable during start, reset pulse success, ELF segment loading through `da_to_va`, and clock disable on stop/remove.
