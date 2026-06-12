# Research: sources/linux/drivers/spi/spi-wpcm-fiu.c

## Purpose
This file implements the Nuvoton WPCM450 Flash Interface Unit as an SPI memory controller. It supports software-controlled UMA transactions for small SPI memory operations and direct-mapped flash reads through the FIU memory window.

## Important APIs/Data Structures
`struct wpcm_fiu_spi` stores the device, enabled clock, control-register mapping, memory-window mapping and size, and optional shared-memory syscon regmap used to stall host memory accesses. `struct wpcm_fiu_op_shape` maps supported `spi_mem_op` shapes to execution functions.

Important `spi_controller_mem_ops` callbacks are `wpcm_fiu_supports_op()`, `wpcm_fiu_exec_op()`, `wpcm_fiu_adjust_op_size()`, `wpcm_fiu_dirmap_create()`, and `wpcm_fiu_direct_read()`. UMA helpers include `wpcm_fiu_set_opcode()`, `wpcm_fiu_set_addr()`, `wpcm_fiu_set_data()`, `wpcm_fiu_get_data()`, and `wpcm_fiu_do_uma()`.

## Control Flow
Probe allocates a SPI host, maps the `control` register resource, enables the FIU clock, maps the `memory` resource, records a capped direct-map size, optionally finds the `nuvoton,shm` syscon, initializes burst/window configuration, sets `mem_ops`, exposes four chip selects, fixes min/max speed to the FIU clock rate, and registers the controller.

Operation support is shape-based. Normal operations allow zero or three address bytes, no dummy bytes, and up to four data bytes. Four-byte address operations are split into two UMA cycles with manual chip-select extension. Six-byte RDID is split into two reads. Dummy-byte reads are also split. Opcode `0x0b` fast read matches a special shape whose executor currently returns `-EINVAL`.

For each exec operation, the driver stalls host memory accesses via the optional SHM regmap, selects the matching shape, and runs the shape executor. Direct-map creation validates read-only mappings that fit within the 16 MiB per-chip window, and direct reads copy from the memory-mapped flash window with chip-select-relative offsets.

## Dependencies
The driver depends on platform/OF, clocks, MMIO byte accessors, SPI memory APIs, regmap/syscon for optional host stalling, resource-named memory mappings, and the SPI MEM core's default operation validation.

## Integration Points
It binds to `nuvoton,wpcm450-fiu`. The controller is memory-operation-only through `ctrl->mem_ops`, with four chip selects and no programmable divider. SPI NOR or other `spi-mem` clients consume this controller through supported operation shapes and optional direct mapping.

## Risks
`wpcm_fiu_exec_op()` stalls host access before executing a matched shape, but successful shape paths do not unstall on return in this file, making host-stall behavior a key risk to inspect in runtime testing. Fast read is advertised by shape matching but returns `-EINVAL`, which may surprise clients if selected. UMA transfers are limited to four data bytes, forcing chunking through `adjust_op_size()`. Direct mapping cannot support flash regions larger than 16 MiB per chip because the SPI MEM core cannot express partial direct maps here.

## Test/Build Signals
Build coverage needs SPI MEM, OF platform, clock, regmap, and syscon support. Runtime signals include successful mapping of `control` and `memory` resources, correct fixed speed reporting, supported SPI NOR commands completing through UMA, RDID returning six bytes, 4-byte address operations preserving chip select across split cycles, direct-read mappings bounded to 16 MiB per chip, and absence of UMA timeout messages.
