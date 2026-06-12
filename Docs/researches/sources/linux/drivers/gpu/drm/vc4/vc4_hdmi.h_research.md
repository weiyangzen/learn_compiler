# Research: sources/linux/drivers/gpu/drm/vc4/vc4_hdmi.h

## Purpose

This header defines the private HDMI data model shared by the vc4 HDMI core and PHY implementation. It describes per-SoC HDMI variants, the runtime HDMI controller object, audio bookkeeping, PHY lane identifiers, connector/encoder conversion helpers, and exported PHY entry points for VC4, VC5, and VC6 generations.

## Important APIs/Data Structures

- `enum vc4_hdmi_phy_channel` names the three data lanes and clock lane used by the PHY configuration code: `PHY_LANE_0`, `PHY_LANE_1`, `PHY_LANE_2`, and `PHY_LANE_CK`.
- `struct vc4_hdmi_variant` is the main hardware abstraction. It contains encoder type, ALSA card/debugfs names, maximum pixel clock, register map pointer/count, PHY lane mapping, flags for odd timing restrictions, external IRQ controller usage, HDR support, and function callbacks for resources, reset, CSC, timing, PHY, RNG, audio channel mapping, and HPD.
- `struct vc4_hdmi_audio` embeds ASoC card/link/components, DMA configuration, and a `streaming` flag. It is placed first in `struct vc4_hdmi` so the audio card pointer and HDMI pointer can intentionally alias in `vc4_hdmi_audio_init()`.
- `struct vc4_hdmi` is the central runtime object for each HDMI instance. It embeds a `struct vc4_encoder`, `struct drm_connector`, audio state, delayed SCDC work, DDC adapter, register bases, GPIO, CEC state, clocks, reset, debugfs regsets, locks, saved display mode, packet/SCDC state, output color state, and ALSA jack.
- `connector_to_vc4_hdmi()` and `encoder_to_vc4_hdmi()` are the conversion helpers used throughout KMS, audio, CEC, and PHY code paths.
- Exported PHY prototypes include `vc4_hdmi_phy_*`, `vc5_hdmi_phy_*`, and `vc6_hdmi_phy_*`. VC6 exposes init/disable only; VC4 and VC5 also expose RNG enable/disable hooks.

## Control Flow

- `vc4_hdmi.c` allocates `struct vc4_hdmi`, selects a `struct vc4_hdmi_variant` from OF match data, fills the embedded `struct vc4_encoder` callbacks, and uses the variant callbacks to bind resources and program hardware.
- Connector callbacks use `connector_to_vc4_hdmi()` to recover device state from the DRM connector. Encoder callbacks use `encoder_to_vc4_hdmi()` to recover the same state from the DRM encoder.
- Variant callbacks route generation-specific behavior. For example, BCM2835 uses VC4 register maps, timing setup, CSC setup, and PHY routines; BCM2711 uses VC5 maps and PHY routines with lane mapping; BCM2712 uses VC6 maps and PHY routines.
- Audio callbacks rely on the `audio` member layout and on `saved_adjusted_mode`, `output_bpc`, and `output_format` stored by KMS while holding `mutex`.
- Register accessors in `vc4_hdmi_regs.h` depend on the register-base pointers stored in `struct vc4_hdmi` and the variant register table.

## Dependencies

- DRM connector types and state come from `<drm/drm_connector.h>`.
- CEC message storage comes from `<media/cec.h>`.
- HDMI audio and ASoC integration depend on `<sound/dmaengine_pcm.h>`, `<sound/hdmi-codec.h>`, and `<sound/soc.h>`.
- `vc4_drv.h` provides `struct vc4_encoder`, `enum vc4_encoder_type`, and other vc4 device state referenced by this header.

## Integration Points

- `vc4_hdmi.c` is the primary consumer of every field in this header.
- `vc4_hdmi_phy.c` consumes `struct vc4_hdmi`, `struct vc4_hdmi_variant`, lane mapping, and PHY prototypes.
- `vc4_hdmi_regs.h` consumes `struct vc4_hdmi` and its register base members to implement inline register reads/writes.
- Other vc4 KMS code interacts with the embedded `struct vc4_encoder` and saved HVS/KMS state through the common vc4 driver structures.

## Risks

- `struct vc4_hdmi_variant` is a compact hardware contract. Adding a new SoC variant without correctly filling clocks, register tables, max clock, lane mapping, and callbacks can break probe, modeset, HPD, CEC, or audio.
- Locking comments matter: `hw_lock` protects register access, while `mutex` serializes KMS/ALSA/CEC shared state. Code that accesses saved mode, output format, packet RAM state, or SCDC state outside the intended lock can race.
- The audio layout assumptions are non-obvious. `vc4_hdmi_audio_init()` relies on `struct vc4_hdmi_audio.card` and `struct vc4_hdmi.audio` both being at offset zero.
- `packet_ram_enabled`, `scdc_enabled`, `saved_adjusted_mode`, `output_bpc`, and `output_format` are cached state derived from KMS commits. External users must not treat them as independent hardware truth.
- Register base pointers are generation-specific. Accessing a VC5/VC6-only base on a VC4 variant will fail through the register accessor layer.

## Test/Build Signals

- Compile-time signal: this header must remain compatible with both `vc4_hdmi.c` and `vc4_hdmi_phy.c`, including optional CEC/audio-related types.
- Runtime signal: successful HDMI component probe confirms that the selected variant and `struct vc4_hdmi` layout are usable by resource init, connector init, debugfs regsets, and audio init.
- Lockdep signal: register writes through `vc4_hdmi_write()` assert `hw_lock`; paths using cached state should hold `mutex`.
- KUnit signal: HDMI register accessors intentionally call `kunit_fail_current_test()` if real register access is attempted in unit tests, so mock tests should avoid touching live HDMI registers.
