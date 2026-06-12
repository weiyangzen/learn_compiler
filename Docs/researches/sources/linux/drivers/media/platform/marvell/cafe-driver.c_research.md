# Research: sources/linux/drivers/media/platform/marvell/cafe-driver.c

## Purpose
This file is the PCI/platform glue for the Marvell 88ALP01 Cafe CMOS Camera Controller. It initializes Cafe-specific registers, implements the controller's SMBus adapter for sensor communication, instantiates an OV7670 sensor, and delegates V4L2 capture behavior to `mcam-core`.

## Important APIs/Data Structures
- `cafe_camera` wraps `mcam_camera`, PCI device state, the internal I2C adapter, and an SMBus wait queue.
- Cafe-specific register definitions cover sensor GPIO/reset, TWSI/SMBus control, global reset/clock/interrupt registers, and GPIO functional control.
- `cafe_smbus_algo` implements byte-data SMBus read/write operations through Cafe registers.
- `sensor_cfg` and `ov7670_info` describe the built-in OV7670 sensor setup.
- `cafe_pci_driver` registers probe/remove and PM callbacks for `PCI_DEVICE_ID_MARVELL_88ALP01_CCIC`.

## Control Flow
Module init registers the PCI driver. Probe allocates state, enables PCI, maps MMIO, requests the shared IRQ, initializes Cafe global registers, creates the SMBus adapter, registers the V4L2 device, sets up an async I2C match for OV7670, calls `mccic_register()`, publishes the sensor clock, and creates the I2C client. Remove and error paths unwind through `mccic_shutdown()`, V4L2 unregister, SMBus shutdown, IRQ free, PCI unmap, and device disable.

Interrupt handling reads `REG_IRQSTAT`, passes frame IRQs into `mccic_irq()` when registered, clears TWSI IRQs, and wakes SMBus waiters. SMBus transfers program `REG_TWSIC0/1`, wait for register-status completion, and report timeout or error.

## Dependencies
- PCI, I2C, wait queues, interrupts, MMIO, clkdev, and V4L2 device APIs.
- Shared Marvell camera core via `mcam-core.h`.
- OV7670 media sensor platform data.

## Integration Points
- `mcam->plat_power_up` and `mcam->plat_power_down` connect Cafe GPIO/reset handling to the shared core's power sequence.
- The Cafe IRQ handler bridges platform interrupt status to `mccic_irq()`.
- The internal SMBus adapter lets the OV7670 subdevice bind through normal I2C and V4L2 async paths.

## Risks
- SMBus handling contains hardware-specific delays and timeout workarounds, making timing regressions likely on real hardware.
- The sampled source shows a duplicated `spin_lock_irqsave()` in the read path before reading `REG_TWSIC1`; compile and lock-analysis coverage should verify the actual tree state.
- Cafe uses vmalloc mode by default and cannot use S/G in the shared core, so buffer-mode overrides must be validated.
- Global Cafe registers are shared with other functions in the multifunction chip, so reset/clock programming can affect non-camera blocks.

## Test/Build Signals
- Build with `CONFIG_VIDEO_CAFE_CCIC`.
- PCI probe should log Cafe version, register an I2C adapter, bind OV7670, and register a V4L2 video device.
- Runtime tests should exercise SMBus read/write, suspend/resume, frame IRQ delivery, and remove with no open file handles.
