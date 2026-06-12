# Research: sources/linux/sound/soc/amd/vangogh/pci-acp5x.c

## Purpose

`pci-acp5x.c` is the Vangogh ACP5x PCI parent driver. It filters ACP configuration policy, powers/resets the ACP block, detects I2S mode, creates ACP5x DMA/DAI/machine child devices, and manages PCI/resource/PM lifecycle.

## Important APIs/Data Structures

- `struct acp5x_dev_data` stores mapped ACP base, selected audio mode, resources, and four child platform devices.
- `acp5x_power_on()`, `acp5x_reset()`, `acp5x_init()`, and `acp5x_deinit()` implement ACP lifecycle.
- `snd_acp5x_probe()` is the PCI probe path for AMD ACP device ID `0x15e2` revision `0x50`.
- Child devices are `acp5x_i2s_dma`, two `acp5x_i2s_playcap` instances, and `acp5x_mach`.
- PM callbacks suspend/resume by deinitializing and reinitializing ACP.

## Control Flow

Probe first checks `snd_amd_acp_find_config()`, allowing legacy ACP and a SOF fallback case when Vangogh SOF is not enabled. It filters PCI revision, enables the device, requests regions, maps BAR0, initializes ACP, and reads `ACP_PIN_CONFIG`. In `I2S_MODE`, it allocates resources for full ACP MMIO, SP I2S, HS TDM, and IRQ, then registers the DMA component, two DAI devices, and machine device. Runtime PM is enabled after successful child creation. Remove unregisters I2S-mode children, deinitializes ACP, and releases PCI resources.

## Dependencies

The driver depends on PCI, platform-device, interrupt, delay, runtime PM APIs, `acp5x.h`, and the shared AMD machine-config policy function from the included configuration header.

## Integration Points

It is the parent for `acp5x-pcm-dma.c`, `acp5x-i2s.c`, and `acp5x-mach.c`. Resource ranges and platform names must match those child drivers. It also coordinates with SOF/legacy selection through the config flag check.

## Risks

The driver is revision-locked to `0x50` and I2S-mode-only. The config-policy logic must stay aligned with SOF enablement or the wrong stack may bind. Child registration unwind unregisters only already-created devices by decrementing `i`, which is safer than full-array unregister but still depends on correct loop state.

## Test/Build Signals

Build signals include PCI driver registration and platform-device names matching the ACP5x child drivers. Runtime signals are successful ACP power/reset polling, `ACP_PIN_CONFIG` reporting I2S mode, four child devices registering, Vangogh machine DMI probe running, and suspend/resume completing ACP deinit/init.
