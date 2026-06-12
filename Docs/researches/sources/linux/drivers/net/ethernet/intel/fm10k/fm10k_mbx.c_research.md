# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_mbx.c

## Purpose

`fm10k_mbx.c` implements the fm10k mailbox transport layer. It provides FIFO management, PF/VF mailbox framing with CRC and sequence tracking, switch-manager mailbox framing with version negotiation, message enqueue/dequeue, TLV parser dispatch, connection/disconnection state handling, and the two public mailbox initializers used by hardware-specific code.

## Important APIs/data structures

- Public initializers: `fm10k_pfvf_mbx_init()` configures a PF/VF mailbox, and `fm10k_sm_mbx_init()` configures a PF/switch-manager mailbox.
- Operation table: both initializers populate `struct fm10k_mbx_ops` callbacks for `connect`, `disconnect`, `rx_ready`, `tx_ready`, `tx_complete`, `enqueue_tx`, `process`, and `register_handlers`.
- FIFO helpers: `fm10k_fifo_init()`, `fm10k_fifo_enqueue()`, `fm10k_fifo_head_drop()`, `fm10k_fifo_used()`, `fm10k_fifo_unused()`, and copy helpers manage circular DWORD FIFOs backed by `mbx->buffer`.
- PF/VF state machine: `fm10k_mbx_connect()`, `fm10k_mbx_disconnect()`, `fm10k_mbx_process()`, and message-type handlers implement closed/connect/open/disconnect transitions.
- Switch-manager state machine: `fm10k_sm_mbx_connect()`, `fm10k_sm_mbx_disconnect()`, `fm10k_sm_mbx_process()`, and version/reset handlers implement SM FIFO semantics.
- Message integrity: `fm10k_crc_16b()`, `fm10k_fifo_crc()`, `fm10k_mbx_update_local_crc()`, and `fm10k_mbx_verify_remote_crc()` maintain running CRC coverage across mailbox data and headers.
- TLV integration: `fm10k_mbx_dequeue_rx()` calls `fm10k_tlv_msg_parse()` with registered `struct fm10k_msg_data` handlers after complete messages arrive.

## Control flow

Initialization validates the message handler table, chooses mailbox registers and memory windows, initializes Tx/Rx FIFOs from the embedded buffer, seeds state and CRC/version fields, and installs callback functions. PF/VF mailboxes choose VF or PF register offsets based on `hw->mac.type` and `id`; switch-manager mailboxes use the global mailbox and PF mailbox memory region.

Transmit begins when a caller invokes `mbx->ops.enqueue_tx()`. The common enqueue path rejects closed/disconnecting mailboxes, pushes a TLV message into the Tx FIFO if space exists, polls the mailbox while waiting for space when necessary, updates busy counters on failure, and starts processing when no data is currently in flight.

PF/VF processing reads and clears mailbox interrupt state, reads the remote header, validates reserved/type/head/tail/size fields, dispatches by message type, creates an error reply on validation or processing failure, and writes the local header plus interrupt bits back to hardware. Connect messages negotiate max message size and transition to open when both sides agree. Data messages copy newly announced mailbox memory into the Rx FIFO, validate TLV message lengths, verify CRC, parse complete messages, pull acknowledged Tx data, and generate a data reply. Disconnect and error messages drain, reset, or reconnect depending on current state.

Switch-manager processing shares the same FIFO copy and TLV dequeue primitives but uses a different header layout. It validates SM tail/head/version/error fields, treats version 0 as reset negotiation, treats version 1 as active data transfer, aligns transfers to complete TLV message boundaries, and falls back to connect/reset headers on errors.

Disconnect for both protocols first moves to `FM10K_STATE_DISCONNECT`, disables mailbox interrupts while triggering the peer, polls for graceful closure up to `FM10K_MBX_DISCONNECT_TIMEOUT`, then forcibly closes/reset work and drops remaining Tx FIFO contents if needed.

## Dependencies

- Local mailbox definitions from `fm10k_mbx.h` and hardware/type/TLV definitions included through `fm10k_common.h`.
- Hardware register access via `fm10k_read_reg()` and `fm10k_write_reg()`.
- TLV helpers and parser contracts: `FM10K_TLV_DWORD_LEN()`, `fm10k_tlv_msg_parse()`, `struct fm10k_msg_data`, and `struct fm10k_tlv_attr`.
- Kernel primitives: `memcpy`, `memmove`, `udelay`, and memory barriers (`wmb`, `rmb`).
- Error constants from fm10k headers, including mailbox-specific negative values and broader driver errors such as `FM10K_ERR_PARAM` and `FM10K_ERR_RESET_REQUESTED`.

## Integration points

- Hardware-specific PF/VF and SM setup code calls `fm10k_pfvf_mbx_init()` or `fm10k_sm_mbx_init()` and then uses the populated `mbx->ops`.
- PCI interrupt handlers in `fm10k_pci.c` process mailbox interrupts by calling hardware mailbox callbacks that ultimately depend on `mbx->ops.process()`.
- Netdev MAC/VLAN update code queues switch-manager messages through mailbox enqueue paths and relies on readiness from `tx_ready`/`tx_complete`.
- SR-IOV code outside the listed files uses the PF/VF mailbox to communicate between PF and VFs.

## Risks

- The head/tail encoding intentionally excludes index 0 and all-ones values in PF/VF mailboxes. Changing arithmetic helpers can silently break wrap behavior.
- CRC state is cumulative across the connection; missing a reset or updating the wrong span can force mailbox reconnect loops.
- Incoming TLV length validation occurs as data is pushed into the Rx FIFO. A regression can let oversized or partial messages corrupt FIFO accounting.
- `fm10k_mbx_enqueue_tx()` returns 0 even after it records a busy/drop-style condition in some cases; callers may need to rely on mailbox stats or readiness, not only the return value.
- SM mailbox version negotiation differs from PF/VF connect headers; mixing assumptions between the two protocol paths can break switch-manager communication.
- Disconnect paths deliberately drop uncompleted transactions after timeout, so callers must not assume all queued messages survive teardown.

## Test/build signals

- Build signal: exported initializers `fm10k_pfvf_mbx_init()` and `fm10k_sm_mbx_init()` must match prototypes in `fm10k_mbx.h`.
- Static validation signal: `fm10k_mbx_validate_handlers()` rejects malformed handler arrays with missing functions, non-increasing IDs, invalid TLV attribute ordering, or missing terminators.
- Runtime signals: mailbox stats fields in `struct fm10k_mbx_info` track busy, dropped, message, DWORD, mbmem, and parse-error counters.
- Failure signals include `FM10K_MBX_ERR_HEAD`, `FM10K_MBX_ERR_TAIL`, `FM10K_MBX_ERR_SIZE`, `FM10K_MBX_ERR_CRC`, and `FM10K_MBX_ERR_SRC`, often followed by generated error/reset headers.
- No test or build commands were run for this research pass.
