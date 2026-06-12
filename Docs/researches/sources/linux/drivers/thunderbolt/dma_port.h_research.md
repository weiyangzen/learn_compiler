# Research: sources/linux/drivers/thunderbolt/dma_port.h

## Purpose
`dma_port.h` declares the DMA configuration mailbox interface for Thunderbolt switches. It is the small public API used by NVM/DROM and firmware-update code to allocate a DMA mailbox handle and perform flash read, flash write, authentication, status, and power-cycle operations.

## Important APIs/Data Structures
- `struct tb_dma_port` is an opaque mailbox handle implemented in `dma_port.c`.
- `DMA_PORT_CSS_ADDRESS` is the magic address used for CSS header writes.
- `DMA_PORT_CSS_MAX_SIZE` caps CSS payload size at 128 bytes.
- Public functions are `dma_port_alloc()`, `dma_port_free()`, `dma_port_flash_read()`, `dma_port_flash_write()`, `dma_port_flash_update_auth()`, `dma_port_flash_update_auth_status()`, and `dma_port_power_cycle()`.

## Control Flow
Callers pass a `struct tb_switch` to `dma_port_alloc()` and receive a mailbox handle when the NHI/DMA port is found. They use that handle for active-region reads, non-active-region writes, update authentication, status polling, or power cycling. `dma_port_free()` ends the handle lifetime; the header does not expose mailbox registers or transfer internals.

## Dependencies
The header includes `tb.h` for Thunderbolt switch types and Linux size constants. It forward-declares `struct tb_switch` and `struct tb_dma_port` to keep consumers independent of the private mailbox layout.

## Integration Points
`eeprom.c` and NVM/firmware-update code consume this API for DROM and flash access. Switch management code owns the mailbox allocation lifetime and stores the resulting pointer on `struct tb_switch` when supported.

## Risks
- The API does not encode whether a given address targets active or non-active flash; callers must follow the documented conventions.
- Authentication and power-cycle calls can affect controller availability, so callers must sequence them with path teardown and device lifetime management.
- `dma_port_flash_update_auth_status()` returns positive `1` to signal available status, unlike typical errno-only APIs; callers must handle that tri-state result.

## Test/Build Signals
Build signals are successful inclusion by DMA mailbox and NVM/DROM users. Runtime signals are the presence of a non-NULL DMA port on capable switches and successful flash read/write/auth workflows through the implementation.
