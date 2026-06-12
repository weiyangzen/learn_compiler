# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_common_defs.h

## Purpose

This header provides common ENA ABI definitions shared by admin and communication code, primarily the ENA specification version and the 48-bit device memory address format.

## Important APIs/Data Structures

- `ENA_COMMON_SPEC_VERSION_MAJOR` and `ENA_COMMON_SPEC_VERSION_MINOR` identify the common ENA spec version as `2.0`.
- `struct ena_common_mem_addr` stores a DMA address as a 32-bit low part, 16-bit high part, and reserved 16-bit field.

## Control Flow

The file has no runtime control flow. Its structure is filled by helper code such as `ena_com_mem_addr_set()` and embedded in admin command structures that pass host DMA addresses to the device.

## Dependencies

The header relies on fixed-width kernel integer types being available in the include context. It is included by `ena_admin_defs.h` and `ena_com.h`.

## Integration Points

Admin commands use `ena_common_mem_addr` for queue bases, control buffers, host info, debug areas, PHC output memory, and RSS buffers. `ena_com.c` converts Linux `dma_addr_t` values into this layout and validates them against `ena_dev->dma_addr_bits`.

## Risks

ENA devices operate with up to 48-bit physical addresses. If callers provide addresses beyond the negotiated device width, commands must reject them before programming the device. The reserved field must remain zero according to the ABI expectation.

## Test/Build Signals

Build confirms the type is available to all ENA ABI headers. Runtime signals include successful admin commands that carry DMA addresses, especially queue creation, RSS indirect buffers, PHC shared memory, and host attribute programming.
