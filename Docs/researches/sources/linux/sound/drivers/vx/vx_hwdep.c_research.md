# Research: sources/linux/sound/drivers/vx/vx_hwdep.c

## Purpose

`vx_hwdep.c` manages Digigram VX firmware loading and final ALSA device creation after firmware is available. Despite the filename, it uses kernel firmware requests rather than exposing a userspace hwdep upload path in this version.

## Important APIs and Data Structures

- `MODULE_FIRMWARE()` entries declare all VX firmware blobs under `vx/`.
- `snd_vx_setup_firmware(struct vx_core *chip)` selects firmware names based on `chip->type`, requests each blob, loads each stage through `chip->ops->load_dsp()`, and creates PCM/mixer devices.
- `snd_vx_free_firmware(struct vx_core *chip)` releases retained firmware references under `CONFIG_PM`.
- The local `fw_files[VX_TYPE_NUMS][4]` table maps VX board types to optional bootstrap, Xilinx, boot, and DSP images.

## Control Flow

Firmware setup loops over four possible firmware stages. Missing entries in the table are skipped. For each present stage, the code builds a `vx/<name>` path, calls `request_firmware()`, dispatches the blob to hardware-specific `load_dsp()`, marks Xilinx loaded after stage 1, and either stores the firmware for power-management resume or releases it immediately.

After all firmware stages load, the function creates PCM devices with `snd_vx_pcm_new()`, creates common mixer controls with `snd_vx_mixer_new()`, invokes optional hardware-specific control setup, marks the device and chip initialized, and registers the ALSA card.

## Dependencies

The file depends on Linux firmware APIs, module firmware metadata, memory allocation headers, ALSA core/hwdep includes, and `<sound/vx_core.h>`. It relies on VX hardware type constants and operation callbacks supplied by the concrete VX driver.

## Integration Points

This is the transition point from hardware firmware loading to ALSA-visible device registration. It calls into `vx_core.c` via the hardware `load_dsp` callback, into `vx_pcm.c` for PCM creation, into `vx_mixer.c` for mixer controls, and optional hardware-specific controls through `chip->ops->add_controls`.

## Risks

Firmware table entries must match installed firmware filenames and board types. A failure after some firmware references are retained can leave setup incomplete until devres/card teardown. Under `CONFIG_PM`, firmware references remain stored for resume and must be released by `snd_vx_free_firmware()`. Device registration is deferred until after PCM and mixer creation, so any failure keeps the card invisible.

## Test and Build Signals

Build signals include firmware declarations appearing in module metadata and successful linking of `snd_vx_setup_firmware()` and `snd_vx_free_firmware()`. Runtime signals include successful `request_firmware()` for the expected board type, Xilinx-loaded status after stage 1, PCM and mixer devices appearing only after firmware load, optional hardware controls registering, card registration success, and resume reusing retained firmware when power management is enabled.
