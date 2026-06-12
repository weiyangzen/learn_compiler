# Research: sources/linux/drivers/gpu/drm/i915/display/intel_lpe_audio.c

## Purpose
Creates and manages the i915-to-HDMI-LPE-audio bridge used on Atom-era platforms when the regular HD-audio controller is absent.

## Important APIs and Data Structures
Exports `intel_lpe_audio_init()`, `intel_lpe_audio_teardown()`, `intel_lpe_audio_irq_handler()`, and `intel_lpe_audio_notify()`. Uses `display->audio.lpe.irq`, `display->audio.lpe.platdev`, `struct intel_hdmi_lpe_audio_pdata`, platform resources for IRQ and MMIO, and a minimal `irq_chip`.

## Control Flow
Detection checks Valleyview/Cherryview and absence of specific PCI HD-audio devices. Setup allocates an IRQ descriptor, installs a simple IRQ handler, creates a `hdmi-lpe-audio` platform device with MMIO/IRQ resources and platform data, and writes a VLV audio chicken bit. IRQ handling forwards display audio IRQs through `generic_handle_irq()`. Notifications update per-port ELD/pipe/link data under a spinlock, mute or unmute the amp register, and calls the audio driver's callback if present.

## Dependencies
Depends on PCI resource access, platform device registration, IRQ APIs, runtime PM, ACPI/Linux device infrastructure, `intel_audio_regs.h`, `intel_de`, and public LPE audio platform data definitions.

## Integration Points
The separate ALSA `hdmi-lpe-audio` driver probes the platform device. Display audio enable/disable paths call `intel_lpe_audio_notify()` with ELD and link state. Parent display IRQ code calls `intel_lpe_audio_irq_handler()`.

## Risks
The file-level documentation warns about module removal ordering and possible use-after-free if the audio driver remains installed after i915 removes the platform device. `lpe_audio_platdev_destroy()` intentionally leaks a small DMA mask allocation because platform-device lifetime cannot be proven. The visible source contains a duplicated `drm_err(display->drm,` line in setup, which is a compile risk in this snapshot.

## Test and Build Signals
Test on Valleyview/Cherryview systems with and without HD-audio PCI devices, LPE audio playback, HDMI/DP ELD updates, IRQ forwarding, teardown/reprobe, and runtime PM. Build with `I915` enabled and audio platform data available.
