# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/link_hwss_hpo_frl.c

## Purpose
Implements the HWSS backend for HPO FRL links, primarily HDMI FRL stream attribute setup. It reuses virtual no-op stream setup/reset because this file only needs to program FRL stream attributes.

## Important APIs/Data Structures
- Defines static `hpo_frl_link_hwss`.
- Exports `can_use_hpo_frl_link_hwss()` and `get_hpo_frl_link_hwss()`.
- Uses `struct hpo_frl_stream_encoder`, `struct pipe_ctx`, `struct dc_stream_state`, and FRL borrow parameters from `stream->link->frl_link_settings`.

## Control Flow
- Attribute setup counts ODM combine segments by walking `pipe_ctx->next_odm_pipe`.
- It calls `hdmi_frl_set_stream_attribute` with timing, FRL borrow params, and ODM segment count.
- Availability is true when `link_res->hpo_frl_link_enc` is present.

## Dependencies
- Includes `link_hwss_hpo_frl.h`, `core_types.h`, and `virtual/virtual_link_hwss.h`.
- Depends on HPO FRL stream encoder callback support and populated FRL link settings.

## Integration Points
- Selected for HPO FRL-capable resources during HDMI FRL programming.
- Shares the common `struct link_hwss` interface with DIO, HPO DP, DPIA, and virtual backends.

## Risks
- Only stream attribute setup is specialized; incorrect selection when additional link programming is required would miss physical setup hooks.
- ODM segment counting assumes a well-formed linked list of ODM pipes.

## Test/Build Signals
- Build must resolve `link_hwss_hpo_frl.h` and virtual HWSS declarations.
- Runtime validation should include HDMI FRL modes with and without ODM combine.
