# Research: sources/linux/drivers/net/fjes/fjes_hw.c

## Purpose

This file implements the low-level hardware and shared-memory protocol for the fjes driver. It maps device registers, resets the device, allocates command/status and endpoint ring buffers, issues firmware commands, manages endpoint sharing and zoning, handles endpoint stop coordination, and controls device debug tracing.

## Important APIs/Data Structures

- Public hardware lifecycle functions include `fjes_hw_init`, `fjes_hw_exit`, `fjes_hw_reset`, `fjes_hw_request_info`, `fjes_hw_register_buff_addr`, and `fjes_hw_unregister_buff_addr`.
- Shared endpoint buffer helpers include `fjes_hw_setup_epbuf`, `fjes_hw_epbuf_rx_is_empty`, `fjes_hw_epbuf_rx_curpkt_get_addr`, `fjes_hw_epbuf_rx_curpkt_drop`, and `fjes_hw_epbuf_tx_pkt_send`.
- `struct fjes_hw`, `struct fjes_hw_info`, `struct ep_share_mem_info`, `union ep_buffer_info`, command request/response unions, and `enum ep_partner_status` are the central data structures.
- Register helpers `fjes_hw_rd32`, `rd32`, and `wr32` access the mapped XSCT register block.
- Work callbacks `fjes_hw_update_zone_task` and `fjes_hw_epstop_task` process deferred zone and endpoint-stop transitions.

## Control Flow

- `fjes_hw_init` maps device memory, resets hardware, masks interrupts, initializes work/locks, reads max and local endpoint IDs, allocates endpoint buffers and command/status memory, initializes command registers, and allocates a debug trace buffer.
- Command operations fill the shared request buffer, call `fjes_hw_issue_request_command`, validate response lengths/codes, translate hardware status into errno, and update share/unshare bitmaps.
- Sharing registration passes physical addresses for every 4 KiB page of TX and RX vmalloc endpoint buffers to firmware; unshare reverses that command and clears `buffer_share_bit`.
- Ring helpers treat endpoint buffers as a metadata page plus fixed-size frame slots, using head/tail/count fields to detect empty/full state.
- Zone update work requests current endpoint info, computes endpoints to share, unshare, or interrupt for stop, then performs the needed commands and queues unshare-watch work.
- Endpoint-stop work marks stop completion in shared RX status and wakes the adapter unshare watcher.

## Dependencies

- Local hardware definitions from `fjes_hw.h`, register definitions from `fjes_regs.h`, adapter state from `fjes.h`, and tracepoints from `fjes_trace.h`.
- Linux MMIO, memory region, vmalloc, page-to-physical translation, mutex, spinlock, workqueue, sleep, bit operations, and Ethernet/VLAN helpers.
- `fjes_main.c` owns the workqueues and uses `hw->back` to connect hardware work back to the adapter.

## Integration Points

- `fjes_probe` calls `fjes_hw_init`; remove and error paths call `fjes_hw_exit`.
- `fjes_open`, zone-update work, and resource cleanup call request-info/register/unregister helpers under `hw_info.lock`.
- TX and RX paths in `fjes_main.c` use the endpoint ring helpers to enqueue and consume frames.
- Ettool dump operations call `fjes_hw_start_debug` and `fjes_hw_stop_debug`.
- Interrupt handling uses `fjes_hw_capture_interrupt_status`, `fjes_hw_set_irqmask`, and `fjes_hw_raise_interrupt`.

## Risks

- Hardware command buffers are shared across command types and must be protected by `hw_info.lock`; concurrent use would corrupt requests/responses.
- The file converts vmalloc pages to physical addresses for firmware; page-count, alignment, and buffer-size calculations must stay consistent with `EP_BUFFER_INFO_SIZE`.
- Ring full/empty macros rely on the head/tail convention where tail starts at one; off-by-one changes can drop packets or overwrite unread frames.
- `fjes_hw_init` allocates the debug trace buffer after setup without checking allocation failure, so dump support can be unavailable even when hardware init succeeds.
- Zone and stop work coordinate multiple bitmaps plus shared status fields; races can leave endpoints shared when zoning says they should be unshared.

## Test/Build Signals

- Build signal: all tracepoints declared in `fjes_trace.h` must match the command structures and enums used here.
- Probe signal: reset, endpoint ID reads, command-register initialization, and endpoint buffer allocation must complete before netdev registration.
- Runtime signal: endpoint share/unshare commands, zone updates, TX/RX ring movement, interrupt raising/masking, MTU changes, and debug start/stop exercise this file.
- Failure signal: `-ENOMSG` response-length errors, `-EBUSY` command timeouts, bad endpoint statuses, ring stalls, or failed resets indicate problems in command protocol or register access.
