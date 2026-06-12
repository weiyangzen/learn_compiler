# Research: sources/linux/drivers/media/pci/bt8xx/bttv-driver.c

## Purpose
Core V4L2 PCI driver for Brooktree/Conexant Bt848/Bt849/Bt878/Bt879 analog capture cards. It owns PCI probe/remove, MMIO setup, interrupt handling, V4L2 video/VBI/radio device registration, control programming, input/norm selection, resource arbitration between video and VBI capture, and module lifecycle.

## Important APIs/Data Structures
Global `bttvs[]` and `bttv_num` track up to `BTTV_MAX` devices. `bttv_tvnorms[]` describes analog standards, timing, crop bounds, VBI starts, and SRAM timing table selection; `formats[]` maps V4L2 pixel formats to Bt848 color formats. The main exported helpers are `check_alloc_btres_lock()`, `free_btres_lock()`, `init_irqreg()`, and `bttv_gpio_tracking()`. V4L2 surfaces are `bttv_fops`, `bttv_ioctl_ops`, `radio_fops`, `radio_ioctl_ops`, and templates for video/radio devices. `bttv_s_ctrl()` maps standard and private controls to Bt848 registers and audio GPIO/subdevice calls.

## Control Flow
`bttv_init_module()` validates module buffer parameters, checks chipsets, registers the `bttv-sub` bus, then registers the PCI driver. `bttv_probe()` allocates `struct bttv`, enables PCI and 32-bit DMA, maps BAR0, registers V4L2 state, requests IRQ, detects the card, builds the main RISC DMA program, initializes hardware, registers I2C, card/tuner/subdevices, video/VBI/radio devices, and optional IR. Streaming uses videobuf2 queue ops: prepare builds RISC programs, queue links buffers, streamon claims resources, and interrupts switch active buffers. `bttv_irq()` acknowledges device interrupts, advances field counters, wakes I2C waiters, dispatches GPIO IR, switches VBI/video buffers on RISC IRQ flags, automutes on HLOCK changes, and disables interrupt sources on lockup. Remove/suspend/resume stop DMA/IRQs, preserve GPIO and active buffer state, and unwind registration.

## Dependencies
Depends on PCI, V4L2 core, V4L2 controls/events, videobuf2 DMA-SG, tuner/audio subdevices, saa6588 RDS commands, I2C setup from `bttv-i2c.c`, GPIO helpers from `bttv-gpio.c`, RISC helpers from `bttv-risc.c`, VBI helpers from `bttv-vbi.c`, card tables and board hooks declared in `bttv.h`, and Bt848 register definitions from `bt848.h` through `bttvp.h`.

## Integration Points
Registers a `pci_driver` named `bttv` for Brooktree capture IDs. Creates V4L2 video, VBI, and optional radio nodes, plus a read-only `card` sysfs attribute on the video device. Uses `v4l2_device_call_all()` to drive tuner/audio/video subdevices. Adds `dvb` bttv subdevices for DVB-capable cards and asynchronously requests `dvb-bt8xx`. Provides shared resource and interrupt setup APIs used by the VBI/RISC files.

## Risks
The file mixes long-lived global device indexing with hotplug teardown; callers of legacy exports rely on `bttvs[]` validity and the `shutdown` flag. Video and VBI line ownership is subtle: crop/VBI changes can fail with `-EBUSY` when scanline regions overlap. IRQ paths manipulate DMA slots under spinlock and include lockup recovery that masks interrupts. Hardware timing, PLL, and card GPIO tables are board-specific and hard to validate without physical devices. Some probe error paths jump after partial hardware setup, so changes must preserve unwind ordering.

## Test/Build Signals
Build requires the Bt8xx media driver stack, V4L2, videobuf2 DMA-SG, PCI, I2C, and referenced tuner/audio/RDS interfaces. Runtime signals include successful PCI probe logs, `/dev/video*`, `/dev/vbi*`, optional `/dev/radio*` registration, working `VIDIOC_QUERYCAP`, format enumeration, streamon/streamoff without `SCERR`/`OCERR`, I2C interrupt completion, correct suspend/resume restoration, and clean module unload without active DMA or IRQ timeout warnings.
