# Research: sources/linux/drivers/net/ethernet/ti/davinci_cpdma.h

## Purpose

`davinci_cpdma.h` is the public contract for TI CPDMA Ethernet DMA support. It defines controller setup parameters, channel statistics, callback signatures, descriptor status helpers, EOI values, channel lifecycle APIs, submission APIs, interrupt controls, rate/weight controls, and extended CPDMA control identifiers.

## Important APIs/Data Structures

- `struct cpdma_params` supplies the CPDMA core with device/MMIO pointers, descriptor memory addresses/sizes/alignment, channel count, soft-reset capability, minimum packet size, bus frequency, descriptor pool sizing, and extended-register availability.
- `struct cpdma_chan_stats` records enqueue/dequeue, allocation, runt, busy, requeue, and teardown counters.
- `cpdma_handler_fn` is the completion callback signature: `void (*)(void *token, int len, int status)`.
- Opaque `struct cpdma_ctlr` and `struct cpdma_chan` hide implementation details from MAC drivers.
- `enum cpdma_control` names extended controls such as TX rate-limit mask, idle command, error-frame copying, RX ownership flip, fixed TX priority, error status fields, and RX buffer offset.
- Macros expose RX source port extraction, VLAN encapsulation status, max channel count, and interrupt EOI values.

## Control Flow

- A MAC driver fills `cpdma_params`, creates a controller, creates TX/RX channels with callbacks, starts the controller/channels, submits buffers, processes completions, then stops and destroys channels/controller.
- The caller can prequeue RX buffers before activation through idle-submit APIs, then use normal submit APIs only when channels are active.
- Completion callbacks receive the original token and are expected to free, recycle, or account for the associated buffer.

## Dependencies

- Requires Linux integer/bit macros and DMA address types through the including context.
- Implemented by `davinci_cpdma.c` and consumed by Ethernet MAC drivers such as `davinci_emac.c`.

## Integration Points

- DaVinci EMAC uses the API to allocate one TX and one RX channel, submit SKB data buffers, and process completions from NAPI.
- Status macros allow RX handlers to interpret source port and VLAN encapsulation bits from descriptor completion status.
- Descriptor budget and rate APIs integrate with ethtool or driver-specific resource tuning where exposed by callers.

## Risks

- `CPDMA_MAX_CHANNELS` is `BITS_PER_LONG`, so channel table sizing depends on architecture word size; callers must still respect hardware `num_chan`.
- `cpdma_params` mixes CPU physical, hardware DMA, and MMIO addresses; incorrect address domains can corrupt descriptors.
- Public control IDs do not encode access permissions; callers must handle `-ENOTSUPP`, `-EINVAL`, `-ENOENT`, and `-EPERM` from implementation.

## Test/Build Signals

- Header consumers should compile with both 32-bit and 64-bit kernel configurations because channel limits derive from `BITS_PER_LONG`.
- API coverage comes from successful controller/channel lifecycle, submit/process callbacks, interrupt masking, EOI writes, and descriptor count/rate configuration in dependent Ethernet drivers.
