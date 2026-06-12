# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/virtual/virtual_link_encoder.c

## Purpose
This file implements a virtual link encoder used for virtual display paths. Most hardware operations are no-ops, while validation always succeeds, a conservative max-link capability is reported, and construction initializes the generic link encoder metadata for virtual output.

## Important APIs/data structures
- `virtual_link_encoder_construct()` fills `struct link_encoder` fields, assigns the virtual function table, sets `SIGNAL_TYPE_VIRTUAL`, and chooses `ENGINE_ID_VIRTUAL`.
- Static `virtual_lnk_enc_funcs` implements the generic link encoder interface with no-op methods for setup, output enable/disable, lane settings, PHY pattern, MST table update, and DIG connection.
- `virtual_link_encoder_get_max_link_cap()` returns four lanes, high link rate, and 0.5% downspread as a default capability.
- `virtual_link_encoder_destroy()` frees the encoder object and nulls the caller's pointer.

## Control flow
Construction stores context, encoder ID, HPD source, connector, transmitter, output signal mask, and preferred engine. Calls through most function pointers intentionally discard their arguments and perform no hardware work. Destroy releases memory with `kfree`.

## Dependencies
The file includes DM service headers for allocation/free helpers and the virtual link encoder header. It depends on the generic `link_encoder` interface and display type definitions for signals, lanes, rates, spread, and initialization data.

## Integration points
The virtual encoder plugs into the same link encoder interface as physical DIO encoders, allowing upper layers to route virtual display operations without special-casing every method. It integrates with memory ownership through the `.destroy` callback.

## Risks
Because validation always returns true and most operations are no-ops, this encoder must only be used for virtual paths where no physical link training, HPD, AUX, or output programming is required. The default max-link capability is synthetic and should not leak into physical link policy.

## Test/build signals
Build signals are successful linkage of the virtual encoder and generic link encoder function table. Runtime signals include virtual display creation/destruction without leaks, no attempted physical register access, and upper-layer handling of `SIGNAL_TYPE_VIRTUAL`.
