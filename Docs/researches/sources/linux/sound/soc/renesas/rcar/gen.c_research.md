# Research: sources/linux/sound/soc/renesas/rcar/gen.c

## Purpose
`gen.c` abstracts generation-specific MMIO layout into pseudo-registers. It maps ADG, SSI, SSIU, SCU, and Gen4 SDMC resources, creates regmap fields for `enum rsnd_reg`, and provides `rsnd_mod_read/write/bset` used by every R-Car sound module.

## Important APIs/Data Structures
- `struct rsnd_gen` stores base mappings, physical addresses, regmaps, regmap fields, and register names.
- `struct rsnd_regmap_field_conf` describes pseudo-register id, offset, per-id stride, and name.
- `rsnd_mod_read()`, `rsnd_mod_write()`, and `rsnd_mod_bset()` are the common register access APIs.
- `rsnd_gen_get_phy_addr()` and `rsnd_gen_get_base_addr()` provide DMA/debug address lookups.
- `rsnd_gen_probe()` selects Gen1, Gen2/Gen3, or Gen4 resource mappings.

## Control Flow
Probe allocates `struct rsnd_gen`, then calls a generation-specific setup routine. Each setup maps named platform resources with `devm_ioremap_resource()`, creates 32-bit MMIO regmaps, allocates regmap fields for each pseudo-register, and records base/physical addresses. Module register accesses later resolve the field by enum and index it using either the module id or module-specific command id override.

## Dependencies
The file depends on platform named MMIO resources, regmap MMIO, `enum rsnd_reg` from `rsnd.h`, and module id semantics supplied by each `rsnd_mod_ops`. It is the register backend for ADG, SSI, SSIU, SRC, CTU, MIX, DVC, CMD, and debugfs.

## Integration Points
All module files call `rsnd_mod_*` APIs instead of direct MMIO. DMA address calculations use physical resource addresses from this file. Debugfs register dumps use both physical and virtual base helpers. Core probe calls `rsnd_gen_probe()` before every module probe so register access is available during subsequent initialization.

## Risks
A missing register mapping produces runtime errors rather than compile-time failures. `rsnd_mod_id_cmd()` lets modules override indexing, so incorrect `.id`, `.id_sub`, or `.id_cmd` callbacks can write the wrong hardware instance. Generation mappings are compact and shared across Gen2/Gen3, which increases the risk of SoC-specific register differences being hidden. `rsnd_gen*_probe()` ORs return codes, which can blur the first failing resource.

## Test/Build Signals
Build should catch enum/table name mismatches. Runtime signals include successful mapping of named resources (`adg`, `ssi`, `ssiu`, `scu`, `sdmc`, `audmapp` where applicable), no unsupported register access logs, correct debugfs physical addresses, and working read/write traces under dynamic debug. Gen1, Gen2/3, and Gen4 device-tree variants need separate coverage.
