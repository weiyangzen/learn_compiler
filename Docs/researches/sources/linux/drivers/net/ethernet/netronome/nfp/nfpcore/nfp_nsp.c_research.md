# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nsp.c

## Purpose
This file implements the NFP Service Processor command protocol. It opens the NSP resource, validates ABI support, executes commands through NSP CSRs, and handles buffer or DMA-backed command payloads.

## Important APIs/Data Structures
Private types include `enum nfp_nsp_cmd`, `struct nfp_nsp`, `struct nfp_nsp_command_arg`, `struct nfp_nsp_command_buf_arg`, and `struct nfp_nsp_dma_buf`. Public APIs include NSP open/close, ABI getters, firmware load/flash, MAC reinit, stored firmware load, HWInfo lookup/set, firmware loaded query, versions query, module EEPROM read, media read, and wait/reset helpers.

## Control Flow
`nfp_nsp_open()` acquires `NFP_RESOURCE_NSP` and validates status magic/ABI. Commands write buffer and command registers, wait for start clear and busy clear, then decode status/result fields. Buffer commands use the default NSP buffer when large enough or build scatter-gather DMA descriptors when supported.

## Dependencies
It depends on `nfp_resource.c`, CPP scalar/bulk reads and writes, DMA mapping APIs, firmware buffers, Linux timing helpers, and ABI feature predicates declared in `nfp_nsp.h`.

## Integration Points
NSP is the management firmware channel used by port table reads/writes, sensor/identify commands, firmware loading, HWInfo policy lookup, version reporting, EEPROM access, and media-link-mode retrieval.

## Risks
Command timeouts, ABI minor-version gates, DMA alignment constraints, and partial buffer sizes are critical. Firmware error codes are translated to negative errno values, with optional extended messages for firmware-load failures.

## Test/Build Signals
Runtime signals include ABI unsupported logs, busy NSP errors, command timeout logs, default buffer too small errors, DMA SG failures, and firmware loading status messages. Successful ETH table and firmware queries validate the path.
