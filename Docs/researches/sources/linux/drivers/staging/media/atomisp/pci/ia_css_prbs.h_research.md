# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_prbs.h

## Purpose
This header defines PRBS input configuration for pseudo-random test input streams.

## Important APIs/Data Structures
`enum ia_css_prbs_id` selects one of three PRBS generators. `N_CSS_PRBS_IDS` tracks enum size. `struct ia_css_prbs_config` stores generator ID, horizontal/vertical blanking, and two seeds for pixel components.

## Control Flow
There is no executable flow. Stream configuration embeds this struct in the input source union when `IA_CSS_INPUT_MODE_PRBS` is selected.

## Dependencies
The file has no external includes and is intentionally small.

## Integration Points
`ia_css_stream_public.h` includes it for `struct ia_css_stream_config.source.prbs`. Input-system test and validation paths program the PRBS generator from this data.

## Risks
The interface is marked deprecated and non-portable. Adding or removing PRBS IDs requires updating `N_CSS_PRBS_IDS`; otherwise array sizing and validation can drift.

## Test/Build Signals
Build signals are minimal. Runtime validation comes from PRBS stream mode producing deterministic input patterns for the configured seeds and blanking.
