# Research: sources/linux/drivers/video/fbdev/via/via-core.c

## Purpose
`via-core.c` is the PCI/core module for the VIA multifunction framebuffer device. It owns the single global `viafb_dev`, maps MMIO/framebuffer memory, initializes IRQ control, creates platform subdevices, provides optional VX855 DMA services, coordinates PM hooks, and registers the PCI driver.

## Important APIs/Data Structures
Important objects include `global_dev`, default and OLPC port configuration arrays, `viafb_enabled_ints`, optional `viafb_vx855_dma_descr`, `viafb_subdev_info`, and the PCI ID table. Exported APIs include `viafb_irq_enable()`, `viafb_irq_disable()`, optional `viafb_request_dma()`, `viafb_release_dma()`, `viafb_dma_copy_out_sg()`, `viafb_pm_register()`, and `viafb_pm_unregister()`.

## Control Flow
Module init checks `fb_modesetting_disabled("viafb")`, initializes fb/i2c/gpio drivers, and registers the PCI driver. PCI probe removes aperture conflicts, enables the PCI device, chooses port config, maps MMIO/fb memory, initializes interrupt state, creates subdevices, then calls `via_fb_pci_probe()`. Remove reverses subdevices, fbdev teardown, MMIO unmap, and PCI disable. Suspend/resume walks registered PM hooks in reverse/forward order.

## Dependencies
It depends on Linux PCI, platform, aperture, interrupt, DMA, PM, and VIA core/i2c headers plus `via-gpio.h` and `global.h`.

## Integration Points
It instantiates `viafb-gpio`, `viafb-i2c`, and optional camera subdevices. `viafbdev.c` handles framebuffer registration through `via_fb_pci_probe/remove`. Camera code may consume exported IRQ/DMA helpers.

## Risks
The driver assumes one VIA fbdev device globally. Subdevice creation ignores failures, so partial functionality is expected. Framebuffer-size detection relies on chipset function-3 PCI config. DMA timeout handling logs but returns success.

## Test/Build Signals
Build varies with `CONFIG_VIDEO_VIA_CAMERA` and PM options. Runtime validation should cover PCI probe/remove, aperture conflict handling, fallback framebuffer mapping sizes, OLPC port config, suspend/resume hook order, and optional VX855 DMA.
