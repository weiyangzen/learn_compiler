# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfi_cna.h

## Purpose

`bfi_cna.h` defines firmware mailbox message formats for CNA-adjacent port and CEE/DCBX/LLDP operations. Within this subset it supplies common-module protocol definitions used during BNA IOCETH initialization and shared firmware services.

## Important APIs/Data Structures

Port opcodes are `enum bfi_port_h2i` and `enum bfi_port_i2h`, with generic request/response structures and a stats request carrying a DMA address. CEE opcodes are `enum bfi_cee_h2i_msgs` and `enum bfi_cee_i2h_msgs`. CEE structures include reset, config-get, stats-get, and corresponding response types. The unions `bfi_port_h2i_msg_u`, `bfi_port_i2h_msg_u`, `bfi_cee_h2i_msg_u`, and `bfi_cee_i2h_msg_u` collect per-class mailbox payloads.

## Control Flow

The header has no executable flow. A caller fills a `struct bfi_mhdr` with the relevant message class/opcode, optionally supplies a DMA address for stats/config transfer, and sends it through the IOC mailbox infrastructure. Firmware replies use matching I2H opcodes generated with `BFA_I2HM()`.

## Dependencies

It includes `bfi.h` for common message headers, DMA address encoding, and opcode direction mapping, plus `bfa_defs_cna.h` for CNA-specific data definitions outside this file set. It is indirectly related to `bna_enet.c`, which attaches CEE and claims CEE DMA memory during IOCETH initialization.

## Integration Points

`bna_ioceth_init()` in `bna_enet.c` calls `bfa_nw_cee_attach()` and `bfa_nw_cee_mem_claim()` before MSGQ attach. Those CEE helpers use this header's protocol definitions to exchange CEE configuration and statistics with firmware. The port message definitions share the common `BFI_MC_*` message-class system from `bfi.h`.

## Risks

The structures are firmware ABI and packed; accidental padding or endian mistakes can break CEE/port management. The generic port response carries both status and message tag, so tag mismatches can confuse asynchronous completions. Because CEE memory is carved from a common DMA block, wrong size assumptions in dependent modules can overlap MSGQ or flash buffers.

## Test/Build Signals

Build signals include CEE and port helpers compiling with these unions and opcodes. Runtime signals include successful CEE config/stat replies, valid command status in `bfi_cee_get_rsp` and `bfi_cee_stats_rsp`, and no DMA corruption in the shared common-module allocation used by `bna_ioceth_init()`.
