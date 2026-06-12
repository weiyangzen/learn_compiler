# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_cmd.c

## Purpose
This file implements the mthca firmware command interface, including HCR/doorbell posting, polling or event-driven completion, mailbox allocation, status translation, and wrappers for initialization, memory mapping, queue, QP, CQ, EQ, SRQ, MAD, and multicast commands.

## Important APIs/Data Structures
- `struct mthca_cmd_context` tracks event-driven command completion, token, status, result, and immediate output.
- `mthca_cmd_init()` maps the HCR and creates the command mailbox DMA pool.
- `mthca_cmd_use_events()` switches from polling to command EQ completions; `mthca_cmd_use_polling()` switches back for shutdown.
- `mthca_alloc_mailbox()` / `mthca_free_mailbox()` manage 4 KB firmware mailboxes.
- Public wrappers such as `mthca_QUERY_FW`, `mthca_QUERY_DEV_LIM`, `mthca_INIT_HCA`, `mthca_MAP_ICM`, `mthca_SW2HW_CQ`, `mthca_MODIFY_QP`, and `mthca_MAD_IFC` encode firmware command mailboxes and modifiers.

## Control Flow
Commands pass through `mthca_cmd_box()`, `mthca_cmd()`, or `mthca_cmd_imm()`. Early boot uses `mthca_cmd_poll()`, which posts to HCR and waits for the GO bit to clear. After EQ setup, `mthca_cmd_wait()` allocates a token context, posts with event completion enabled, waits on a completion, and returns status or immediate output. Hardware command posting is serialized by `hcr_mutex`, with optional firmware command doorbells if supported and requested.

## Dependencies
- Includes PCI, completion, scheduler, module, MMIO, RDMA MAD, local config register, command, device, and memfree headers.
- Uses `MTHCA_GET`/`MTHCA_PUT` for endian-safe mailbox fields.
- Depends on ICM iteration helpers for `MAP_FA`, `MAP_ICM`, and auxiliary ICM mapping.
- Receives command events from `mthca_eq.c` through `mthca_cmd_event()`.

## Integration Points
- `mthca_main.c` uses firmware queries and init/close commands during probe, setup, remove, and restart.
- `mthca_eq.c`, `mthca_cq.c`, QP/SRQ/MR/multicast code use SW2HW/HW2SW and query wrappers for resource state transitions.
- `mthca_mad.c` tunnels management datagrams through `mthca_MAD_IFC()`.

## Risks
- Firmware may starve commands, so timeouts are deliberately broad; timeout recovery must tolerate late completions with stale tokens.
- Mailbox field offsets are hardware ABI; incorrect packing or endian conversion breaks firmware commands.
- The source contains duplicate declarations/defines in some regions, which would be a build signal to check if this subset is intentionally transformed or needs cleanup.
- Doorbell posting relies on firmware-provided offsets staying within one page.

## Test/Build Signals
- Build signals include successful compilation of all command wrappers and no duplicate-declaration errors in this source snapshot.
- Runtime signals include successful `QUERY_FW`, `QUERY_DEV_LIM`, `INIT_HCA`, command IRQ `NOP`, and clean fallback from event-driven commands to polling during shutdown.
