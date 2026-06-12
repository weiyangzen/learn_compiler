# Research: sources/linux/drivers/soc/mediatek/mtk-cmdq-helper.c

## Purpose
This file implements helper APIs for building and managing MediaTek CMDQ command packets and mailbox clients. CMDQ lets display and media drivers enqueue register writes, waits, polls, jumps, and logic operations for execution by the GCE command queue hardware.

## Important APIs/Data Structures
The internal instruction format is `struct cmdq_instruction`, a packed representation of CMDQ opcodes and operands. Exported APIs include `cmdq_dev_get_client_reg()`, `cmdq_mbox_create()`, `cmdq_pkt_create()`, `cmdq_pkt_write()`, masked write variants, secure/address-based write helpers, event helpers such as `cmdq_pkt_wfe()`, `cmdq_pkt_set_event()`, polling helpers, `cmdq_pkt_logic_command()`, `cmdq_pkt_assign()`, jump helpers, and `cmdq_pkt_eoc()`.

## Control Flow
Clients create a mailbox channel, allocate a DMA-mapped packet buffer, append command instructions, and later destroy the packet/client. `cmdq_pkt_append_command()` is the common append path and detects insufficient packet space while still updating the required command size. Address-based helpers build extra commands to load physical address high bits into special-purpose registers before issuing indirect read/write operations.

## Dependencies
The file depends on mailbox, DMA mapping, device tree parsing, and `<linux/soc/mediatek/mtk-cmdq.h>`. `cmdq_dev_get_client_reg()` depends on the optional `mediatek,gce-client-reg` property; without it, the client falls back to physical-address packet write helpers.

## Integration Points
MMSYS and MUTEX drivers use CMDQ helpers for register programming when command queue support is available. Display and media drivers can use the exported symbols to construct command streams that synchronize with hardware events.

## Risks
Packet buffer sizing is caller-sensitive: appends after exhaustion return `-ENOMEM`, but the packet size counter continues to grow so callers can retry with a larger buffer. Event IDs are validated against `CMDQ_MAX_EVENT`, but many register offsets and masks are caller-provided and require hardware-specific correctness. Address helpers rely on `pkt->priv.mminfra_offset` and `shift_pa` from mailbox private data.

## Test/Build Signals
Build is controlled by `CONFIG_MTK_CMDQ`. Useful tests include compiling with mailbox support, creating packets with too-small buffers, exercising subsys and physical-address write paths, and checking command output for write, mask, poll, event, and jump helpers.
