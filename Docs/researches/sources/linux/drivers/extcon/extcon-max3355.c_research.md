# Research: sources/linux/drivers/extcon/extcon-max3355.c

## Purpose
This platform driver supports Maxim MAX3355 USB OTG chips using GPIOs. It reports USB host or peripheral extcon state based on the ID output GPIO and controls the chip shutdown GPIO.

## Important APIs and Data Structures
`struct max3355_data` stores the extcon device, ID GPIO descriptor, and shutdown GPIO descriptor. The supported cables are `EXTCON_USB`, `EXTCON_USB_HOST`, and `EXTCON_NONE`.

## Control Flow
Probe allocates state, obtains the `id` GPIO as input and `maxim,shdn` GPIO as output high, allocates/registers extcon, converts ID GPIO to an IRQ, requests a both-edge threaded IRQ, stores driver data, and performs initial detection by calling the IRQ handler. The handler reads ID: high clears host and simulates USB peripheral attach; low clears peripheral and sets host attach. Remove drives shutdown low.

## Dependencies
The driver depends on GPIOLIB, extcon provider APIs, platform devices, interrupts, and OF matching for `maxim,max3355`.

## Integration Points
It publishes connector role through the extcon class and uses firmware-provided GPIO names. `IRQF_NO_SUSPEND` keeps ID detection active across suspend paths where allowed.

## Risks
Because the chip only exposes ID detection, the driver simulates peripheral attach when host is detached; that may not match real VBUS/device cable state. Missing or inverted GPIO descriptions will invert role behavior. Shutdown is only driven low on remove, not through runtime PM.

## Test and Build Signals
Build requires extcon and GPIO support. Runtime signals include successful acquisition of both GPIOs, IRQ registration, initial extcon state publication, extcon toggles on ID GPIO edges, and shutdown GPIO low after unbind.
