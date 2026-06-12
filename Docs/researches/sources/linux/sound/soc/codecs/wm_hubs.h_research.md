# Research: sources/linux/sound/soc/codecs/wm_hubs.h

## Purpose

`wm_hubs.h` declares the shared WM899x analogue hub interface used by concrete codec drivers. It defines the shared private-data prefix structure, exported controls, and helper functions for analogue controls/routes, platform-data handling, DC-servo IRQ completion, VMID/bias handling, and Class W updates.

## Important APIs/Data Structures

- `struct wm_hubs_data` holds shared analogue state: DC-servo correction/readback/startup flags, cache list, Class W predicate, mic-bias delays, lineout mode and active flags, DC-servo completion state, and component pointer.
- `wm_hubs_spkmix_tlv` is an exported speaker-mixer TLV array.
- `wm_hubs_hpl_mux` and `wm_hubs_hpr_mux` are exported DAPM controls for headphone source selection.
- Public helper prototypes cover adding controls/routes, handling analogue platform data, DC-servo completion IRQs, VMID enable, bias-level handling, and Class W updates.

## Control Flow

- This header has no executable control flow.
- Concrete codec drivers embed `struct wm_hubs_data` as the first member of private data, then call the helper functions implemented in `wm_hubs.c` from probe, route setup, IRQ, and bias paths.

## Dependencies

- Kernel completion, interrupt, and list headers.
- ALSA control declarations and a forward declaration of `struct snd_soc_component`.
- The implementation depends on WM8993/WM8994 register definitions, but this header intentionally exposes only the shared state and helper API.

## Integration Points

- The first-member requirement lets shared code recover `wm_hubs_data` through component driver data owned by the concrete codec.
- Codec drivers use the exported mux controls inside their own DAPM widget/route definitions.
- Board configuration is passed into `wm_hubs_handle_analogue_pdata()` instead of duplicating register setup.

## Risks

- Violating the first-member layout requirement can corrupt shared-state access.
- Callers must initialize route/control helpers before relying on DC-servo cache or completion state.
- The header exposes mutable fields, so concrete drivers can easily create inconsistent state if they update fields outside the intended helper flow.

## Test/Build Signals

- Build signal is successful inclusion by concrete WM899x codec drivers and successful symbol resolution against `wm_hubs.c`.
- Runtime validation is indirect through successful shared analogue control registration, DAPM route operation, and DC-servo/Class W behavior.
