# Research: sources/linux/drivers/spi/spi-npcm-fiu.c

## Purpose

This file implements the Nuvoton NPCM Flash Interface Unit SPI-MEM controller. It supports memory-mapped direct reads and writes, User Mode Access command execution, multiple FIU instances/chip-select layouts, and a special SPIX mode for byte-wise mapped access.

## Important APIs/Data Structures

`struct npcm_fiu_info` describes FIU instance name, ID, maximum mapping size, and maximum chip-select count. `struct fiu_data` points to the SoC-specific FIU table. `struct npcm_fiu_chip` holds per-chip mapped flash pointer, parent FIU pointer, requested clock rate, and chip-select number. `struct npcm_fiu_spi` stores chip state, selected FIU info, cached direct-read operation, memory resource, regmap, clock, device, and `spix_mode`.

SPI-MEM hooks are `npcm_fiu_mem_ops`: `exec_op`, `dirmap_create`, `dirmap_read`, and `dirmap_write`. Important helpers include `npcm_fiu_set_drd()`, `npcm_fiu_direct_read()`, `npcm_fiu_direct_write()`, `npcm_fiu_uma_read()`, `npcm_fiu_uma_write()`, `npcm_fiu_manualwrite()`, `npcm_fiu_read()`, and FIUX direct mode setup helpers.

## Control Flow

Probe allocates a SPI host, loads SoC FIU data from OF match, resolves the FIU alias ID, selects the matching FIU info entry, maps the `control` register resource into a regmap, records optional `memory` resource, enables the controller clock, checks the `nuvoton,spix-mode` property, configures SPI-MEM mode bits, setup hook, bus number, memory ops, chip-select count, and registers the controller.

Each SPI child setup stores its chip-select, parent FIU pointer, and desired clock rate. `exec_op` rejects SPIX mode and operations with more than four address bytes. It adjusts the FIU clock to the selected chip's requested rate, then routes data-in operations either to UMA reads without address or chunked UMA reads with address. Data-out/no-data operations are split into UMA command-only, command-plus-address, command-plus-data, or manual write with address and data. Manual write asserts software CS, sends the command/address phase, writes data in 16-byte chunks through UMA write commands, then deasserts software CS.

Direct-map creation checks for a reserved memory resource, disables unsupported direct writes outside SPIX mode, maps a per-chip flash window, enables FIU fixed mapping through NPCM7xx GCR or FIU CFG, and programs direct read/write configuration. Direct-map read/write then use either byte-wise IO in SPIX mode or `memcpy_fromio()`/`memcpy_toio()` with cached DRD configuration updates.

## Dependencies

The driver depends on SPI-MEM, platform/OF probing, regmap MMIO, syscon lookup for NPCM7xx GCR, common clocks, IO memory resources, MMIO copy helpers, and bitfield helpers. It has no IRQ path; UMA commands use regmap polling with `UMA_MICRO_SEC_TIMEOUT`.

## Integration Points

Device-tree compatibles are `nuvoton,npcm750-fiu` and `nuvoton,npcm845-fiu`. FIU selection depends on `of_alias_get_id(..., "fiu")` matching the SoC data table. The optional `memory` resource enables direct-map operations, and `nuvoton,spix-mode` changes direct-map behavior and disables generic `exec_op`. SPI children interact through SPI-MEM only.

## Risks

The FIU alias ID is mandatory and must be within the SoC table. Direct-map support depends on reserved memory resources and, for NPCM750, a compatible syscon GCR node. Direct writes are disabled unless SPIX mode is active. UMA transfers are limited by 16-byte data register chunks and four-byte addresses. `npcm_fiu_read()` decrements `currlen` by 16 even for a shorter final chunk, which works for loop termination but is easy to misread. Clock rate is cached globally per FIU but requested per chip, so multi-chip operation relies on per-operation rate switching.

## Test/Build Signals

Build requires SPI-MEM, regmap, MFD syscon, OF platform, and clock support. Runtime signals include successful FIU alias resolution, regmap initialization, direct-map creation without `nodirmap`, correct GCR/FIU fixed-map programming, UMA polls completing before timeout, successful clock rate switching, and SPI-NOR/SPI-NAND clients reading through direct map or UMA fallback.
