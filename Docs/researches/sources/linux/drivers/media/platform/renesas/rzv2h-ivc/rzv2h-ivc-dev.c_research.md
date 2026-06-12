# Research: sources/linux/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc-dev.c

## Purpose

`rzv2h-ivc-dev.c` implements the platform-device, resource, interrupt, and runtime-PM core for the Renesas RZ/V2H(P) Input Video Control block driver.

## Important APIs/Data Structures

- `rzv2h_ivc_write()` and `rzv2h_ivc_update_bits()` are shared MMIO helpers for the composite IVC driver.
- `rzv2h_ivc_get_hardware_resources()` maps registers and acquires bulk clocks and optional shared resets named `reg`, `axi`, and `isp`.
- `rzv2h_ivc_global_config()` programs global IVC operating mode, interrupt enablement, exposure count, and context mode.
- `rzv2h_ivc_isr()` handles frame-end related interrupts using `ivc->vvalid_ifp` and calls buffer/video helpers implemented in sibling files.
- `rzv2h_ivc_probe()`, `rzv2h_ivc_remove()`, and `rzv2h_ivc_pm_ops` define platform lifecycle and power behavior.

## Control Flow

Probe allocates `struct rzv2h_ivc`, stores driver data, initializes mutex and spinlock, maps MMIO, gets clocks and resets, enables autosuspend runtime PM, obtains the IRQ number, and initializes the media subdevice side through `rzv2h_ivc_initialise_subdevice()`. Runtime resume enables clocks, deasserts resets, programs global configuration, and requests the IRQ. Runtime suspend asserts resets, disables clocks, and frees the IRQ.

The ISR runs under `ivc->spinlock`. The first interrupt after a programmed transfer marks the buffer done; the second interrupt represents post-frame VBLANK completion and schedules the next transfer. Remove deinitializes the video queue/device and subdevice.

## Dependencies

The file depends on the internal `rzv2h-ivc.h` contract, Linux platform device helpers, MMIO, interrupts, runtime PM, clocks, reset controls, and sibling functions such as `rzv2h_ivc_buffer_done()`, `rzv2h_ivc_transfer_buffer()`, `rzv2h_ivc_initialise_subdevice()`, and `rzv2h_deinit_video_dev_and_queue()`.

## Integration Points

It binds OF compatible `renesas,r9a09g057-ivc` to the composite `rzv2h-ivc` driver. It provides shared register helpers and power/IRQ sequencing for the subdevice and video queue files linked by the Makefile.

## Risks

Runtime PM owns IRQ request/free, so callers must hold PM references while expecting interrupts. The ISR assumes `vvalid_ifp` has been primed to two events before interrupts arrive; unexpected ordering triggers a warning. Resource names must match device tree clock/reset names. The global configuration currently supports single-exposure and single-context software/hardware mode only.

## Test/Build Signals

Build signals include successful linkage of the composite IVC driver with sibling source files. Runtime signals include OF probe, clock/reset acquisition, runtime resume programming global registers, IRQ request success, paired interrupt handling that advances buffers, autosuspend after idle, and clean removal through subdevice/video deinitialization.
