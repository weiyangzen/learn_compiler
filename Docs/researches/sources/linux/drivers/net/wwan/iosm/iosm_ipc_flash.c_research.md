# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_flash.c

## Purpose
This file implements modem firmware loading and flash programming over the IOSM devlink SIO channel. It handles PSI boot, EBL boot, EBL capability negotiation, SWID reads, full/partial erase, and FLS image transfer.

## Important APIs/Data Structures
Exports include `ipc_flash_link_establish`, `ipc_flash_boot_psi`, `ipc_flash_boot_ebl`, `ipc_flash_boot_set_capabilities`, `ipc_flash_read_swid`, and `ipc_flash_send_fls`. Internal helpers format EBL packets in `struct iosm_flash_data`, validate EBL responses, and exchange payloads through `ipc_imem_sys_devlink_read/write`.

## Control Flow
The flow starts by opening the devlink channel and reading the link-establishment response. PSI is sent from ROM phase, then EBL is requested via RPSI, length-transferred, payload-transferred, and followed by an EBL response. Capability negotiation edits the EBL response buffer and sends `FLASH_SET_PROT_CONF`. FLS flashing optionally performs full erase, sends secpack or region data, checks erase completion, writes raw image chunks, and finishes with `FLASH_SEC_END` on the last region.

## Dependencies
It depends on devlink state, coredump helpers, flash definitions, MMIO execution stage checks, and IMEM devlink I/O.

## Integration Points
Called from devlink flash update paths and IMEM boot setup. PSI ACK `0x00 0xCD` triggers coredump list collection.

## Risks
The code uses strict response lengths, polling timeouts, packed firmware headers, and casts from byte buffers to integer structures. Bad firmware sizes, endian assumptions, or timeout tuning can make flashing fail or hang.

## Test/Build Signals
Compile signals include available devlink and firmware APIs. Runtime evidence includes PSI ACK notifications, EBL response length match, erase-check completion, SWID status messages, and successful final FLS response.
