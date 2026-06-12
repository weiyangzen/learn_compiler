# Research: sources/linux/drivers/hsi/clients/nokia-modem.c

## Purpose
This file implements the HSI client driver that represents Nokia modem hardware on devices such as the Nokia N900, N950, and N9. It manages modem GPIO exports, reset indication interrupts, and creation of child HSI clients for SSI protocol and CMT speech services.

## Important APIs/Data Structures
- Module parameter `pm` enables or disables userland-based power-management GPIO export.
- `struct nokia_modem_gpio` pairs a GPIO descriptor with its device-tree name.
- `struct nokia_modem_device` stores the reset-indication tasklet and IRQ, device pointer, GPIO array, GPIO count, and child `hsi_client` pointers for SSI protocol and CMT speech.
- `nokia_modem_gpio_probe()` gets GPIOs from device tree, validates `gpio-names`, exports them, and creates sysfs links.
- `nokia_modem_probe()` sets up reset IRQ handling, optional GPIO export, and child clients named `ssi-protocol` and `cmt-speech`.
- `nokia_modem_remove()` removes child clients, unexports GPIOs, disables IRQ wake, and kills the tasklet.

## Control Flow
Probe requires a device-tree node. It allocates `struct nokia_modem_device`, maps the first device-tree IRQ as the modem reset indication line, initializes a tasklet, requests the IRQ using its trigger type, and enables IRQ wake. If `pm` is enabled, it obtains all unnamed indexed GPIOs, validates the number of `gpio-names`, exports each GPIO, and links it under the modem device in sysfs.

After hardware resources are prepared, probe creates an HSI child client named `ssi-protocol`, attaches its driver, then creates a child client named `cmt-speech` and attaches that driver. Reset IRQs schedule the tasklet, and the tasklet calls `ssip_reset_event()` on the SSI protocol child when present. Error paths remove any child clients already created, unexport GPIOs, disable IRQ wake, and kill the tasklet.

Remove performs the inverse cleanup: CMT speech child first, SSI protocol child second, GPIO unexport, driver data clear, IRQ wake disable, and tasklet kill.

## Dependencies
- Linux GPIO descriptor and GPIO sysfs export APIs.
- Device tree APIs for compatible matching, IRQ parsing, and `gpio-names` lookup.
- HSI APIs for client creation/removal, port lookup, and driver registration.
- SSI protocol API `ssip_reset_event()` for reset indication forwarding.
- Tasklet and IRQ APIs for deferred reset handling.

## Integration Points
- Device-tree compatible strings are `nokia,n900-modem`, `nokia,n950-modem`, and `nokia,n9-modem`.
- Child HSI clients named `ssi-protocol` and `cmt-speech` bind to their respective HSI client drivers.
- The reset indication IRQ integrates hardware modem reset state with the SSI protocol driver.
- Optional GPIO sysfs links expose modem control GPIOs for userland power-management workflows.

## Risks
- `nokia_modem_gpio_unexport()` is called on error and remove paths even when `pm` may be disabled or GPIO probing may have failed before all entries were initialized; correctness relies on zeroed managed allocation and `gpio_amount`.
- Probe defers if a child driver is missing, but it has already allocated resources and may have exported GPIOs that must be cleaned up exactly once.
- Tasklet-based reset forwarding assumes the SSI protocol child remains valid while interrupts are enabled.
- GPIOs are requested as `GPIOD_OUT_LOW`, so device-tree ordering and naming directly affect modem control behavior.

## Test/Build Signals
- Build requires `CONFIG_NOKIA_MODEM` with HSI, SSI protocol, and CMT speech enabled.
- Device-tree tests should validate compatible matching, reset IRQ mapping, GPIO count versus `gpio-names`, and child HSI client creation.
- Runtime tests should cover probe deferral when child drivers are unavailable, reset IRQ delivery to `ssip_reset_event()`, `pm=0` behavior, sysfs GPIO link creation/removal, and remove/error cleanup ordering.
