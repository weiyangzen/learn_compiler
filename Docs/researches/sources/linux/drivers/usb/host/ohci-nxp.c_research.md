# Research: sources/linux/drivers/usb/host/ohci-nxp.c

## Purpose
`ohci-nxp.c` is platform glue for NXP LPC32xx-style OHCI controllers using an ISP1301 USB transceiver. It handles clock enablement, transceiver configuration, host-mode start/stop, and registration of the shared OHCI HCD driver.

## Important APIs/data structures
- Uses global `isp1301_i2c_client` acquired from `isp1301_get_client()`.
- `isp1301_configure_lpc32xx()`, `isp1301_vbus_on()`, and `isp1301_vbus_off()` program ISP1301 registers over SMBus.
- `ohci_nxp_start_hc()` and `ohci_nxp_stop_hc()` toggle `HOST_EN` in a mapped USB OTG status/control register and switch VBUS.
- `ohci_hcd_nxp_driver` is a platform driver with OF match `"nxp,ohci-nxp"`.

## Control flow
Probe resolves an optional DT `transceiver` phandle, obtains the ISP1301 client, coerces a 32-bit DMA mask, enables the USB host clock, configures the transceiver, creates/maps the HCD, obtains IRQ, starts host mode, and calls `usb_add_hcd()`. Remove reverses by removing the HCD, stopping host mode, releasing the HCD, and dropping the ISP1301 device reference.

## Dependencies
Depends on platform resources, OF phandles, common clock framework, I2C SMBus ISP1301 definitions, DMA mask setup, and shared OHCI core via `ohci_init_driver()`.

## Integration points
The driver supplies no OHCI override, so it uses the generic reset/start/stop/hub/URB callbacks. It integrates externally with the ISP1301 transceiver driver and a fixed USB config register region at `USB_CONFIG_BASE + 0x110`.

## Risks
The file explicitly lacks suspend/resume support. The global transceiver pointer assumes a single active instance. Host-mode register mapping is ad hoc inside start/stop and can fail late. ISP1301 programming order is important; errors from SMBus writes are not checked. `platform_get_irq()` failure is converted to `-ENXIO`, losing exact errno.

## Test/build signals
Build with OF, I2C, ISP1301, clock, and OHCI platform support. Runtime signals are successful probe deferral until the transceiver is ready, correct VBUS drive, USB device enumeration, clean remove with transceiver reference release, and no PM expectations for this driver.
