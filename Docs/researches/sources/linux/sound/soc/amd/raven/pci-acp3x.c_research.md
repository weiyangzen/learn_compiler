# Research: sources/linux/sound/soc/amd/raven/pci-acp3x.c

## Purpose

`pci-acp3x.c` is the Raven ACP3x PCI parent driver. It powers and resets the ACP block, detects I2S mode, creates child platform devices for DMA and I2S DAIs, and handles PCI-level runtime/system PM.

## Important APIs/Data Structures

- `struct acp3x_dev_data` stores ACP base, audio mode, child resources/devices, and saved `ACP_PME_EN`.
- `acp3x_power_on()`, `acp3x_reset()`, `acp3x_init()`, and `acp3x_deinit()` control ACP lifecycle.
- `snd_acp3x_probe()` is the PCI probe path for device ID `0x15e2` revision `0x00`.
- The child platform devices are `acp3x_rv_i2s_dma` and three `acp3x_i2s_playcap` instances.
- PM callbacks call ACP deinit/init for suspend/resume.

## Control Flow

Probe filters to Raven revision 0, enables PCI, requests BAR regions, maps the ACP BAR, saves `ACP_PME_EN`, initializes hardware, and reads `mmACP_I2S_PIN_CONFIG`. For `I2S_MODE`, it allocates four resources covering full ACP MMIO, SP I2S registers, BT TDM registers, and the IRQ. It then registers a DMA platform device with all resources plus IRQ flags and three I2S play/capture devices for SP/BT register resources. Runtime PM is enabled after child registration. Remove unregisters children when I2S mode was selected, deinitializes ACP, and releases PCI resources.

## Dependencies

The driver depends on PCI, platform-device, interrupt, delay, runtime PM APIs, and `acp3x.h` for register offsets, mode constants, resource ranges, and MMIO helpers.

## Integration Points

It is the parent for `acp3x-pcm-dma.c` and `acp3x-i2s.c`. The resource layout and platform names must match those child platform drivers. The shared PCI IRQ is passed to the DMA component, which owns period interrupt handling.

## Risks

The platform-device unwind path unregisters all `ACP3x_DEVS` entries even after a partial failure, so null or error entries must be safe in practice. Detection only supports the hard-coded revision and `I2S_MODE`. The saved PME state is restored after power-on, making power sequencing sensitive to prior firmware state.

## Test/Build Signals

Build signals include PCI driver registration for AMD multimedia device `0x15e2`. Runtime signals are successful probe on revision `0x00`, ACP power/reset completion within polling loops, creation of four child devices in I2S mode, and suspend/resume logs showing ACP deinit/init success.
