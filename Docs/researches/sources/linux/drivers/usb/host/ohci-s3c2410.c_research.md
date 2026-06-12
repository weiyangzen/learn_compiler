# Research: sources/linux/drivers/usb/host/ohci-s3c2410.c

## Purpose
`ohci-s3c2410.c` is Samsung S3C2410/S3C24xx OHCI platform glue. It adds board-provided port power and overcurrent handling on top of the shared OHCI root-hub implementation and manages the controller clocks.

## Important APIs/data structures
- Uses `struct s3c2410_hcd_info` platform data with port state, `power_control`, `enable_oc`, and callback fields.
- Global `clk` and `usb_clk` hold `"usb-host"` and `"usb-bus-host"` clocks.
- Overrides `hub_status_data` and `hub_control` after `ohci_init_driver()`.
- `s3c2410_hcd_oc()` is the overcurrent report callback installed into platform data.

## Control flow
Probe powers both ports through platform data, creates/maps the HCD, obtains clocks and IRQ, starts clocks and overcurrent reporting, then calls `usb_add_hcd()`. Custom hub status calls generic `ohci_hub_status_data()` and ORs in any platform overcurrent changes. Custom hub control intercepts port power and overcurrent feature requests, adjusts hub descriptor power/OC characteristics, and augments `GetPortStatus()` results. Remove removes the HCD, stops clocks/OC reporting, and releases the HCD. PM suspend/resume wraps shared OHCI PM with S3C clock stop/start.

## Dependencies
Depends on S3C2410 platform data, clock framework, platform resources, shared OHCI core, and USB hub request definitions.

## Integration points
Platform board code can call `info->report_oc()` to report overcurrent. usbcore hub requests flow through S3C overrides before falling back to generic OHCI logic. Clock management gates the shared HCD lifecycle.

## Risks
The clock pointers are file-global, which limits multi-instance safety. Overcurrent state is maintained outside OHCI hardware and must stay synchronized with hub status change bits. `SetPortFeature(POWER)` exits with the initial `ret = -EINVAL` after setting power, which is suspicious unless callers ignore the return in that path. Platform callbacks may be invoked with local IRQs disabled in overcurrent handling.

## Test/build signals
Build with S3C2410 platform data and clocks. Runtime signals include correct port power callback activity, overcurrent change reporting/clearing, modified hub descriptors for per-port power/OC, enumeration on powered ports, and suspend/resume restoring clocks and OHCI state.
