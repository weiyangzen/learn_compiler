# Research: sources/linux/include/linux/mailbox/brcm-message.h

## Purpose
Defines shared Broadcom mailbox message formats for Broadcom SoCs and mailbox client drivers.

## Important APIs/Data Structures
`enum brcm_message_type` identifies unknown, batch, SPU, and SBA messages. `struct brcm_sba_command` contains command words, DMA command pointer/address, type/response/output flags, response DMA area, and data DMA area. `struct brcm_message` carries a type-specific union for batch message arrays, SPU scatterlists, or SBA command arrays, plus context and error fields.

## Control Flow
Clients create a `brcm_message` of a chosen type. Batch messages carry nested messages and queue/count state; SPU messages carry source/destination scatterlists; SBA messages carry command arrays. The mailbox driver processes the union according to `type` and reports status in `error`.

## Dependencies
Includes `linux/scatterlist.h`; also relies on DMA address and bit macro types available through kernel headers.

## Integration Points
Used between Broadcom mailbox controllers and accelerator/client drivers for batched, crypto/SPU, or SBA command submissions.

## Risks
The union requires `type` to match the active payload. DMA addresses and scatterlists must be valid for the controller. Batch queue counters must be kept consistent with `msgs_count`.

## Test/Build Signals
Tests should exercise each message type, DMA command flag combinations, batch progress/error propagation, and scatterlist handling.
