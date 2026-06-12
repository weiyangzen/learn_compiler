# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_channel.c

## Purpose

This file builds vidtv's hardcoded channel model and derives service-information tables from it. It creates channel services, PAT programs, PMT stream entries, EIT events, service-list descriptors, encoders, and the mux PSI context.

## Important APIs/Data Structures

- Public functions are `vidtv_channel_si_init()`, `vidtv_channel_si_destroy()`, `vidtv_channels_init()`, and `vidtv_channels_destroy()`.
- `vidtv_channel_encoder_destroy()` walks encoder chains and calls each encoder's destroy callback.
- Helper constructors build EIT events, SDT services, PAT programs, PMT sections, and service-list descriptors.
- The file relies on `struct vidtv_channel`, `struct vidtv_mux`, and PSI table/descriptor types.

## Control Flow

- `vidtv_channels_init()` creates the default hardcoded channel chain, currently through the S302M channel initializer.
- `vidtv_channel_si_init()` builds PAT programs from channels, allocates PMT section pointers, creates each PMT from channel streams, builds SDT/NIT/EIT data, and stores the resulting pointers in `m->si`.
- `vidtv_channel_si_destroy()` destroys PSI tables and descriptors owned by the mux SI context.
- `vidtv_channels_destroy()` walks channels, destroys encoder chains, PSI fragments, services, events, and channel objects.

## Dependencies

- Linux allocation, device logging, ratelimit, and integer APIs.
- Vidtv common, encoder, mux, PSI, and S302M headers.
- PSI/descriptor helper functions implemented in files outside this work item.

## Integration Points

- `vidtv_mux_init()` calls channel and SI initialization before PID context initialization.
- `vidtv_mux_push_si()` periodically serializes the PSI tables built here.
- `vidtv_mux_poll_encoders()` walks `m->channels` and calls the encoders installed by this file.

## Risks

- PSI tables must be mutually consistent: PAT program numbers, PMT PIDs, SDT service ids, EIT service ids, and stream PIDs need to line up.
- Error paths during SI construction allocate multiple linked structures and arrays; partial initialization must be destroyed correctly.
- Adding channels or encoders requires updates to both service-information construction and encoder cleanup.

## Test/Build Signals

- Build signal is successful linkage with vidtv PSI and S302M helpers.
- Runtime signals include valid PAT/PMT/SDT/NIT/EIT packets in mux output and a channel that applications can scan and tune.
- Analyzer tools should confirm that PMT streams match emitted PES PIDs and service descriptors.
