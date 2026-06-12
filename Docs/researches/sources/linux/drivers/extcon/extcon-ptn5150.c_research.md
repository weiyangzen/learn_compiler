# Research: sources/linux/drivers/extcon/extcon-ptn5150.c

## Purpose
This file implements an I2C extcon driver for the NXP PTN5150 USB Type-C CC logic device. It detects attached DFP/UFP state and cable orientation, drives an optional VBUS GPIO, updates optional USB role and Type-C orientation switches, and publishes USB/USB-host extcon state.

## Important APIs/Data Structures
- `struct ptn5150_info` contains the I2C client, regmap, extcon device, optional INT and VBUS GPIOs, IRQ work, mutex, Type-C orientation switch, and USB role switch.
- PTN5150 register and bitfield macros define device ID, interrupt status, CC status, cable attach/detach bits, polarity, VBUS detection, and port attachment state.
- `ptn5150_check_state()` is the main decoder for `PTN5150_REG_CC_STATUS`.
- `ptn5150_irq_work()` clears interrupt registers and either checks state or clears all state on detach.
- `ptn5150_work_sync_and_put()` is a devm cleanup action for work cancellation and switch reference release.

## Control Flow
Probe requires an OF node, allocates state, obtains an optional VBUS GPIO, initializes regmap and work, determines the IRQ from `i2c->irq` or an `int` GPIO, requests the IRQ, registers the extcon device, advertises VBUS and Type-C polarity extcon properties, reads and logs device ID, clears existing interrupts, obtains optional connector child resources, obtains the USB role switch, registers devm cleanup, and finally checks current CC state under the mutex.

On an IRQ, the handler schedules work. The work function reads `PTN5150_REG_INT_STATUS`, which clears the interrupt, and if an attach bit is present calls `ptn5150_check_state()`. Otherwise it clears USB host/device extcon state, drives VBUS low, sets USB role to none, and sets Type-C orientation to none. It then reads `PTN5150_REG_INT_REG_STATUS` to clear the latched interrupt-register status.

`ptn5150_check_state()` maps CC polarity to `TYPEC_ORIENTATION_NORMAL`, `REVERSE`, or `NONE`, sets the orientation switch, then maps `DFP_ATTACHED` to USB device role/extcon and `UFP_ATTACHED` to USB host role/extcon. For host mode it uses the CC VBUS detection bit to decide the VBUS GPIO value.

## Dependencies
- I2C, regmap, GPIO descriptor, and threaded IRQ support.
- Extcon provider APIs and extcon property capabilities.
- Type-C mux/orientation switch APIs and USB role switch APIs.
- Device tree child node named `connector` for optional orientation/role switch lookup.

## Integration Points
- Binds as I2C driver `ptn5150` with OF compatible `nxp,ptn5150`.
- Publishes `EXTCON_USB` and `EXTCON_USB_HOST` with VBUS and polarity properties to legacy extcon consumers.
- Updates modern Type-C orientation and USB role switch consumers when the corresponding firmware descriptions exist.
- Resume schedules work to process pending events that may have occurred during suspend.

## Risks
- `typec_switch_set()` is called unconditionally; a missing optional connector can leave `orient_sw` unset unless the Type-C switch helpers tolerate that case.
- Optional VBUS GPIO is explicitly set to `NULL` on `-ENOENT`, but later `gpiod_set_value_cansleep()` calls rely on GPIO helpers tolerating NULL descriptors.
- Detach handling assumes any non-attach interrupt means disconnect; mixed or unexpected interrupt bits could clear state aggressively.
- Role-switch acquisition falls back from device to connector fwnode, but errors are fatal and can prevent extcon-only operation if firmware partially describes a connector.

## Test/Build Signals
- Build requires extcon provider, regmap I2C, GPIO, USB role switch, and Type-C mux APIs.
- Runtime signals include readable device ID, cleared startup interrupts, valid IRQ source, extcon registration, and successful initial state update.
- Test cases should cover DFP attach, UFP attach, detach, CC1/CC2 polarity, optional VBUS GPIO absent/present, role switch and orientation switch errors, and resume processing of a pending interrupt.
