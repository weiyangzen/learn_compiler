# Research: sources/linux/drivers/thunderbolt/dma_test.c

## Purpose
`dma_test.c` is a Thunderbolt/USB4 XDomain service driver that generates and receives DMA traffic for validation. It registers a `dma_test` property directory/service driver, exposes debugfs controls for traffic parameters, allocates NHI rings and XDomain paths, sends patterned frames, receives frames, and reports packet/link/error results.

## Important APIs/Data Structures
- `struct dma_test_frame` wraps a DMA buffer and ring frame and points back to the owning `struct dma_test`.
- `struct dma_test` stores the bound service, parent XDomain, RX/TX rings and hop IDs, requested and observed packet counts, expected link speed/width, CRC and buffer-overflow counters, last result/error, completion, mutex, and debugfs directory.
- Error/result enums map internal failure reasons to human-readable debugfs status strings.
- Debugfs attributes configure `lanes`, `speed`, `packets_to_receive`, `packets_to_send`, and start the test through `test`; `status` reports the previous run.
- Module init/exit functions register/unregister the property directory and `tb_service_driver`.

## Control Flow
Module init allocates a 4 KiB packet pattern, creates a property directory with protocol metadata, registers it under `dma_test`, and registers the Thunderbolt service driver. Probe allocates `struct dma_test`, initializes locking/completion, stores driver data, and creates debugfs controls under the service directory.

When userspace writes `1` to `test`, the driver resets counters, validates that there is at least one direction and that loopback send/receive counts match, optionally configures lane bonding, allocates TX/RX rings, allocates XDomain hop IDs, enables XDomain paths, starts rings, submits receive buffers, submits transmit frames, waits for receive completion when needed, stops rings, disables paths, frees hop IDs/rings, and updates result/error state.

RX callbacks unmap DMA buffers, free packet storage, count received packets, record CRC/buffer-overrun flags, and complete the test when the requested receive count is reached. TX callbacks unmap and free transmit buffers. Suspend deliberately does nothing special because an interrupted debugfs write causes the active test to fail and unwind.

## Dependencies
The driver depends on the Thunderbolt service bus, XDomain APIs, NHI ring allocation and DMA mapping helpers, debugfs, completions, module infrastructure, and property directory registration. It uses `tb_xdomain_alloc_in_hopid()`, `tb_xdomain_alloc_out_hopid()`, `tb_xdomain_enable_paths()`, `tb_xdomain_disable_paths()`, lane bonding helpers, ring callbacks, and `tb_service_get/set_drvdata()`.

## Integration Points
`domain.c` provides the Thunderbolt service bus matching/probe/remove machinery. `debugfs.c` creates the parent service debugfs directory used by this driver. XDomain discovery/login creates `tb_service` devices that match `{ TB_SERVICE("dma_test", 1) }`. Connection-manager path approval is reached through XDomain path enable/disable calls.

## Risks
- `dma_test_submit_rx()` and `dma_test_submit_tx()` return immediately on allocation/mapping failure without freeing previously submitted frames until the stop path cancels the rings; ring cancellation must reliably invoke callbacks.
- Packet payload contents are generated but not checked on receive; result validation relies on packet counts and ring error flags rather than data comparison.
- The debugfs write path holds `dt->lock` across ring setup, transfer, wait, and teardown, serializing control but potentially blocking status/config access for long runs.
- Loopback mode requires equal send/receive counts and uses E2E flow control; mismatched external peers can cause waits, interrupts, or packet-count failures.
- Link speed/width validation happens after transfer against `xd->link_speed`/`xd->link_width`; dynamic link changes can turn an otherwise successful transfer into failure.

## Test/Build Signals
Build signals include successful module compilation and service ID table registration. Runtime signals include the `dma_test` service appearing under a matching XDomain service, debugfs files being created, successful path enable/disable, expected packet counts, zero CRC/overflow errors, and `status` reporting `success`. Failure modes are exposed as named error strings in debugfs.
