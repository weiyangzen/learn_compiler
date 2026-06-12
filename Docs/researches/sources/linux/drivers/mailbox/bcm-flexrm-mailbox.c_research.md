# Research: sources/linux/drivers/mailbox/bcm-flexrm-mailbox.c

## Purpose
This driver exposes Broadcom iProc FlexRM rings as mailbox channels for offload work submission. It converts Broadcom SPU and SBA mailbox messages into hardware descriptor rings, tracks outstanding requests, and reports completions back to mailbox clients.

## Important APIs/Data Structures
- `struct flexrm_mbox` owns the controller, ring array, DMA pools, register base, and debugfs root.
- `struct flexrm_ring` represents one hardware ring, including register base, MSI IRQ, descriptor/completion memory, request bitmap, in-flight message array, and counters.
- Descriptor builders such as `flexrm_header_desc()`, `flexrm_src_desc()`, `flexrm_dst_desc()`, and SBA/SPU write helpers encode the 64-bit FlexRM descriptor format.
- `flexrm_mbox_chan_ops` implements `send_data`, `startup`, `shutdown`, and `peek_data`.
- `struct brcm_message` from `linux/mailbox/brcm-message.h` is the client-facing request format.

## Control Flow
Probe maps the register range, scans for valid ring blocks using `RING_VER_MAGIC`, allocates ring state, sets a 40-bit or fallback 32-bit DMA mask, creates descriptor and completion DMA pools, allocates platform MSIs, and registers one mailbox channel per discovered ring. Startup allocates and initializes the BD ring and completion ring, requests the ring IRQ, sets affinity hints, programs descriptor and completion base addresses, configures MSI coalescing, and activates the ring. Send validates SPU/SBA messages, reserves a request ID, DMA maps SPU scatterlists when needed, checks descriptor space, writes descriptors with header toggle ordering, and advances the ring write offset. IRQ and `peek_data` both process completion descriptors, decode request IDs and errors, unmap DMA, release the request ID, and call `mbox_chan_received_data()`. Shutdown flushes the ring, aborts in-flight requests with `-EIO`, frees IRQs, and releases DMA memory.

## Dependencies
The driver depends on platform MSI support, debugfs, DMA pools, scatterlist DMA mapping, the mailbox framework, Broadcom mailbox message definitions, MMIO registers for each ring, and OF compatible `brcm,iproc-flexrm-mbox`.

## Integration Points
Device tree supplies three mailbox arguments: ring index, MSI completion count threshold, and MSI timer value. Clients submit `BRCM_MESSAGE_SPU`, `BRCM_MESSAGE_SBA`, or `BRCM_MESSAGE_BATCH` requests. Completion is delivered as received data rather than mailbox `txdone`, so the controller sets both txdone IRQ and polling flags false.

## Risks
Descriptor accounting is complex: header expansion, next-table descriptors, toggle-bit validity, and wraparound must stay synchronized with hardware read pointers. Request IDs come from a bitmap and stale completions can produce null message warnings. DMA mapping only applies to SPU messages; SBA addresses are assumed ready for hardware. Shutdown must correctly abort and unmap all outstanding work. The source also contains duplicate `return 0;` in `flexrm_debugfs_conf_show()`, which is harmless but signals stale code.

## Test/Build Signals
Build should cover descriptor helper macros, MSI APIs, debugfs sequence files, and Broadcom message types. Runtime tests should include ring discovery, OF argument rejection, SPU scatterlist mapping/unmapping, SBA descriptor generation, batch submission, IRQ completion, `peek_data()` completion polling, and shutdown with outstanding requests.
