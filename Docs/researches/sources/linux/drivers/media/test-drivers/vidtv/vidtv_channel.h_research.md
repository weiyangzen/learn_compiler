# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_channel.h

## Purpose

This header defines the vidtv channel abstraction used to build hardcoded services, programs, streams, encoders, and event information for generated DVB transport streams.

## Important APIs/Data Structures

- `struct vidtv_channel` stores channel name, transport-stream id, SDT service, PAT program number/program, PMT stream loop, encoder chain, optional EIT events, and `next` channel pointer.
- `vidtv_channel_si_init()` and `vidtv_channel_si_destroy()` create/destroy mux PSI state from channels.
- `vidtv_channels_init()` and `vidtv_channels_destroy()` create/destroy the default channel list.
- `vidtv_channel_s302m_init()` is the channel constructor for the S302M audio-backed test channel.

## Control Flow

- `vidtv_mux_init()` calls `vidtv_channels_init()` when no custom channel list is supplied.
- PSI initialization folds each channel into PAT, PMT, SDT, NIT, and EIT structures stored on the mux.
- During mux polling, each channel's encoder chain is invoked to produce access units that are packetized into PES/TS packets.

## Dependencies

- Linux integer types.
- Vidtv encoder, mux, and PSI headers.
- Concrete channel construction depends on the S302M encoder implementation declared elsewhere.

## Integration Points

- Included by `vidtv_channel.c` and `vidtv_mux.c`.
- Connects service-information generation with elementary-stream generation.
- The mux uses the resulting `m->channels` list and `m->si` tables for periodic TS output.

## Risks

- Channel ownership spans PSI descriptors/tables and encoder resources; destroy paths must release both.
- The abstraction assumes each stream has a corresponding encoder in the channel's encoder chain.
- Custom channel lists supplied to the mux must satisfy the same PAT/PMT/SDT consistency expectations.

## Test/Build Signals

- Compile signal is clean linkage of channel APIs into the bridge module.
- Runtime signal is generated PAT/PMT/SDT/NIT/EIT data that references the hardcoded channel and whose encoder emits valid access units.
