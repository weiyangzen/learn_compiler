# Research: sources/linux/drivers/thunderbolt/dma_port.c

## Purpose
`dma_port.c` implements Thunderbolt DMA configuration mailbox support used mainly for NVM flash access, authentication, and power cycling through a switch's NHI/DMA port. It provides a small mailbox protocol over port config space and is designed to work even when the switch is in safe mode.

## Important APIs/Data Structures
- `struct tb_dma_port` stores the owning switch, the discovered NHI port number, mailbox base offset, and a flexible temporary buffer sized for `MAIL_DATA_DWORDS`.
- Mailbox register constants describe `MAIL_DATA`, `MAIL_IN`, and `MAIL_OUT` layouts, including command, dword count, address, CSS flag, request bit, response bit, and status fields.
- `dma_port_alloc()` discovers the DMA/NHI port and allocates a DMA mailbox object; `dma_port_free()` releases it.
- Public operations are `dma_port_flash_read()`, `dma_port_flash_write()`, `dma_port_flash_update_auth()`, `dma_port_flash_update_auth_status()`, and `dma_port_power_cycle()`.
- `dma_port_read()` and `dma_port_write()` are private config-space helpers using `tb_cfg_request` with relaxed safe-mode matching.

## Control Flow
Allocation probes likely NHI ports 3, 5, and 7 by reading port config dword 2 and matching `TB_TYPE_NHI`. Once allocated, mailbox requests write command bits to `MAIL_IN`, poll `MAIL_IN_OP_REQUEST` until firmware clears it, then read `MAIL_OUT` and translate status bits to errno.

Flash reads build `MAIL_IN_CMD_FLASH_READ` commands and then read up to 16 dwords from `MAIL_DATA`; flash writes first write data into `MAIL_DATA`, then issue `MAIL_IN_CMD_FLASH_WRITE`. CSS header writes are detected by `DMA_PORT_CSS_ADDRESS` and set the CSS bit. The high-level read/write functions delegate block splitting, retries, and byte-level transfers to `tb_nvm_read_data()` and `tb_nvm_write_data()`. Authentication and power-cycle commands issue short mailbox requests and leave final authentication status to a later status read.

## Dependencies
This file depends on the control-channel request engine from `ctl.h`, switch/topology definitions from `tb.h`, register constants from `tb_regs.h`, Linux delay helpers, and NVM block helpers `tb_nvm_read_data()` and `tb_nvm_write_data()`. It uses `tb_route(sw)` and `sw->tb->ctl` to reach the target switch over config space.

## Integration Points
Switch/NVM code allocates `struct tb_dma_port` when a switch supports DMA mailbox access. `eeprom.c` uses `dma_port_flash_read()` as one possible host DROM source. NVM upgrade paths use flash write/auth/status operations and may call `dma_port_power_cycle()` when firmware requires a power cycle.

## Risks
- Safe-mode matching intentionally skips normal config response validation, so corrupted or unexpected responses are less strongly checked than ordinary config reads/writes.
- `dma_port_wait_for_completion()` polls with short 50 ms request timeouts inside a larger timeout; hardware stalls produce repeated control-channel traffic.
- Address and dword count fields are masked into fixed mailbox bit ranges; callers must pass values that fit the firmware protocol.
- CSS writes are special-cased by address and capped in the public write helper; incorrect address selection can write to the wrong flash region.
- Authentication commands may reset the host controller, so callers must not expect normal synchronous completion beyond the initial mailbox acceptance.

## Test/Build Signals
Compilation requires the Thunderbolt core, `dma_port.h`, and NVM helper declarations. Runtime signals include successful DMA port discovery on ports 3/5/7, flash read/write block success through `tb_nvm_*` helpers, mailbox completion before timeout, meaningful auth status from `MAIL_OUT`, and expected errno translation for auth/access failures.
