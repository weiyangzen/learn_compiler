# Research: sources/linux/include/linux/remoteproc/st_slim_rproc.h

## Purpose
This header defines the STMicroelectronics SLIM remoteproc helper interface and private state layout. It describes SLIM instruction/data memory regions, register windows, clocks, allocation, and release helpers.

## Important APIs/data structures
Constants `ST_SLIM_MEM_MAX` and `ST_SLIM_MAX_CLK` bound memory and clock arrays. The memory index enum names `ST_SLIM_DMEM` and `ST_SLIM_IMEM`. `struct st_slim_mem` stores CPU address, bus address, and size. `struct st_slim_rproc` holds the `rproc`, memory array, register mappings, and clock array. APIs are `st_slim_rproc_alloc` and `st_slim_rproc_put`.

## Control flow
A platform driver calls `st_slim_rproc_alloc` with a platform device and firmware name, then uses the returned object to register/control the embedded `rproc`. Teardown calls `st_slim_rproc_put`.

## Dependencies
The header references `struct rproc`, `struct platform_device`, `struct clk`, `phys_addr_t`, `size_t`, and `__iomem` types without including their defining headers here, relying on includer context.

## Integration points
It integrates ST SLIM hardware with the generic remoteproc framework, memory-mapped SLIM core/peripheral registers, firmware loading, and clock management.

## Risks
The fixed memory and clock counts must match hardware and implementation assumptions. Incorrect bus addresses or `__iomem` mappings can corrupt firmware loading or register access.

## Test/build signals
Signals include build coverage for ST SLIM remoteproc users, successful allocation/release, firmware load into IMEM/DMEM, clock enable/disable behavior, and remote processor boot/stop cycles.
