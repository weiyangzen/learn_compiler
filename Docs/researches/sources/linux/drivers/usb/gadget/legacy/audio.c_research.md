# Research: sources/linux/drivers/usb/gadget/legacy/audio.c

## Purpose
This file implements the legacy `g_audio` USB audio gadget. It wraps either UAC2, modern UAC1, or legacy UAC1 function implementations depending on build configuration and exposes module parameters for audio stream characteristics.

## Important APIs and Data Structures
Important state includes `device_desc`, `audio_config_driver`, string tables, `fi_uac2`/`f_uac2` or `fi_uac1`/`f_uac1`, and module parameters for playback/capture channel masks, sample rates, sample sizes, endpoint intervals, and legacy device file/buffer settings. Main callbacks are `audio_bind()`, `audio_do_config()`, and `audio_unbind()`.

## Control Flow
At bind time the driver obtains the selected audio function instance, copies module parameters into its options structure, assigns string IDs, optionally allocates an OTG descriptor, and registers one configuration. The configuration callback creates the concrete UAC function and adds it to the configuration. Unbind releases any function/function-instance objects and frees the OTG descriptor.

## Dependencies
The file depends on libcomposite, selected UAC headers (`u_uac2.h`, `u_uac1.h`, or `u_uac1_legacy.h`), ALSA-related Kconfig dependencies selected by `legacy/Kconfig`, USB string helpers, OTG helpers, and composite option overwrite support.

## Integration Points
`legacy/Kconfig` chooses which UAC function is selected by `GADGET_UAC1` and `GADGET_UAC1_LEGACY`. The function registry supplies `uac2`, `uac1`, or `uac1_legacy`. The generated gadget registers as `g_audio` and exposes audio streams through the underlying function implementation.

## Risks
Compile-time conditionals create three different runtime behaviors in one file, so option structure fields must match the selected header. Module parameters are read-only and copied only during bind. Legacy UAC1 uses file names and buffer sizes instead of the modern virtual sound-card style. OTG descriptor cleanup and partially allocated function instances must be balanced on all error paths.

## Test and Build Signals
Build signals include successful builds for UAC2, UAC1, and UAC1 legacy variants. Runtime signals include host enumeration as USB audio, ALSA stream exposure for modern variants, parameter-controlled sample rates and channel masks, and clean module unload.
