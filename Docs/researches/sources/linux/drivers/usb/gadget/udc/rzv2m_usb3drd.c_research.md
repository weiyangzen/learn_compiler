# Research: sources/linux/drivers/usb/gadget/udc/rzv2m_usb3drd.c

## Purpose
Implements the RZ/V2M USB3 dual-role wrapper driver that controls DRD reset/mode bits and populates child USB3 host/peripheral devices. It is a small platform parent used by the RZ/V2M USB3 peripheral driver to switch between host and device reset states.

## Important APIs/Data Structures
- `rzv2m_usb3drd_probe()` allocates `struct rzv2m_usb3drd`, gets the named `drd` IRQ, maps the DRD register resource, acquires the exclusive reset control, deasserts reset, enables runtime PM, and populates child devices from the device tree.
- `rzv2m_usb3drd_reset(struct device *dev, bool host)` is exported with `EXPORT_SYMBOL_GPL()` and toggles `USB_PERI_DRD_CON_PERI_CON`, `USB_PERI_DRD_CON_HOST_RST`, and `USB_PERI_DRD_CON_PERI_RST` for host or peripheral mode.
- `rzv2m_usb3drd_set_bit()` and `rzv2m_usb3drd_clear_bit()` are read-modify-write helpers over the wrapper register window.
- `rzv2m_usb3drd_remove()` depopulates children, drops runtime PM, disables runtime PM, and asserts reset.

## Control Flow
Probe initializes the wrapper before child devices are created. After reset deassertion and runtime PM resume, `of_platform_populate()` instantiates the USB3 peripheral/host children. Child drivers can retrieve the parent driver data and use the mapped register base or DRD IRQ; the USB3 peripheral driver calls `rzv2m_usb3drd_reset()` during start, stop, and role transitions.

Calling `rzv2m_usb3drd_reset(dev, true)` selects host-side reset behavior by clearing peripheral connection, clearing host reset, and asserting peripheral reset. Calling it with `host == false` selects peripheral behavior by setting peripheral connection, asserting host reset, and clearing peripheral reset.

## Dependencies
Depends on platform device resources, OF child population, runtime PM, reset controls, MMIO accessors, and the public RZ/V2M USB3 DRD header for `struct rzv2m_usb3drd`. It is paired with child drivers that understand the wrapper's `drd_irq` and register layout.

## Integration Points
Registers as platform driver `rzv2m-usb3drd` for compatible `renesas,rzv2m-usb3drd`. Exports `rzv2m_usb3drd_reset()` to GPL modules. The Renesas USB3 peripheral driver uses the parent driver data to access `reg` and `drd_irq` and calls the reset helper for RZ/V2M role changes. Device tree child population is the bridge between this wrapper and the actual host/peripheral controller drivers.

## Risks
The reset helper assumes `dev_get_drvdata(dev)` returns a valid initialized wrapper, so callers must pass the parent DRD device, not a child device without the expected data. Register updates are plain read-modify-write operations with no local locking; concurrent role changes would need external serialization. Probe deasserts reset before runtime PM resume and child population, so error paths must correctly disable PM and reassert reset. Incorrect role polarity would leave either the host or peripheral block held in reset.

## Test/Build Signals
Build with the RZ/V2M USB3 DRD wrapper and its child USB3 drivers. Runtime signals include successful probe for `renesas,rzv2m-usb3drd`, valid `drd` IRQ acquisition, child devices appearing after `of_platform_populate()`, and Renesas USB3 peripheral role changes successfully calling `rzv2m_usb3drd_reset()` without reset-control or PM errors.
