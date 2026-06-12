# Research: sources/linux/drivers/net/ipa/gsi.h

## Purpose

This header defines the public GSI data model and API used by the IPA driver. It exposes the channel, event ring, transaction-pool, and top-level `struct gsi` state needed across IPA modules, plus the lifecycle and channel-control functions implemented in `gsi.c`.

## Important APIs/Data Structures

- `GSI_CHANNEL_COUNT_MAX`, `GSI_EVT_RING_COUNT_MAX`, and `GSI_TLV_MAX` define driver-supported maximums.
- `struct gsi_ring` represents a DMA ring with virtual address, DMA address, element count, and current index.
- `struct gsi_trans_pool` and `struct gsi_trans_info` define fixed-size transaction resources, transaction state indices, TRE availability, and scatterlist/command-payload pools.
- `enum gsi_channel_state` and `enum gsi_evt_ring_state` mirror hardware state values read from registers.
- `struct gsi_channel` stores direction, command-channel flag, TRE/event ring sizes, transfer accounting, transaction info, and NAPI state.
- `struct gsi_evt_ring` binds an event ring to its owning channel.
- `struct gsi` is the top-level GSI object embedded in `struct ipa`, holding register mapping, version, IRQ state, channel/event arrays, completion/mutex state, and a dummy netdev for NAPI.
- Public functions cover setup/teardown, channel control, suspend/resume, modem flow control, early init/exit, and `gsi_channel_tre_max()`.

## Control Flow

The header does not execute code, but it defines the lifecycle contract. Callers perform `gsi_init()` during early IPA initialization, `gsi_setup()` once hardware firmware is ready, then start/stop/reset individual channels as endpoints are enabled or disabled. Suspend paths call either global IRQ disable/enable helpers or per-channel suspend/resume. Teardown reverses setup with `gsi_teardown()` and early resources with `gsi_exit()`.

## Dependencies

It includes Linux completion, mutex, netdevice, and type definitions and the IPA version enum. It forward-declares `struct platform_device`, `struct gsi_trans`, and `struct ipa_gsi_endpoint_data` to keep the public surface narrow while still allowing IPA platform data to initialize channels.

## Integration Points

`struct ipa` embeds `struct gsi`, so IPA lifecycle code owns the storage while `gsi.c` owns most behavior. `gsi_trans.c` uses `struct gsi_channel` and `struct gsi_trans_info` fields to allocate and complete transactions. IPA endpoint and command code use the public channel-control and transaction-capacity APIs. Platform data supplies `struct ipa_gsi_endpoint_data` to `gsi_init()`.

## Risks

Because several internal structures are exposed in the public header, external IPA modules can accidentally couple to fields whose invariants are maintained by `gsi.c` and `gsi_trans.c`. Ring counts must remain powers of two for modulo/index assumptions. Transaction state indices are `u16` and rely on channel TRE counts and modulo arithmetic. `GSI_CHANNEL_COUNT_MAX` and `GSI_EVT_RING_COUNT_MAX` must stay aligned with register and platform-data limits.

## Test/Build Signals

Successful compilation of all IPA modules is the main build signal because this header is included broadly. Runtime validation happens through `gsi_channel_data_valid()` and setup-time hardware discovery, which verify that values stored in these structures are within supported limits. Channel start/stop, NAPI polling, and transaction completion provide behavioral evidence that the structure contracts are respected.
