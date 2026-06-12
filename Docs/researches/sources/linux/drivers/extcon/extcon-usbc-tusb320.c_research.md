# Research: sources/linux/drivers/extcon/extcon-usbc-tusb320.c

## Purpose
This file implements an I2C extcon and optional Type-C class driver for TI TUSB320/TUSB320L USB Type-C CC controllers. It validates the chip signature, reports USB device/host extcon state and polarity, optionally registers a Type-C port and USB role switch, handles accessory/debug modes, and supports changing advertised port mode/current.

## Important APIs/Data Structures
- `struct tusb320_priv` stores device, regmap, extcon, chip operations, current attached state, optional Type-C port/capability, port type, power operation mode, connector fwnode, and USB role switch.
- `struct tusb320_ops` abstracts chip differences for mode setting and revision reading.
- Register macros describe TUSB320 register 8/9/A fields for current advertisement/detection, accessory state, attached state, cable direction, interrupt status, mode select, reset, and TUSB320L termination control.
- `tusb320_extcon_irq_handler()` updates extcon state and polarity.
- `tusb320_typec_irq_handler()` updates Type-C role, mode, orientation, power operation mode, and USB role switch.

## Control Flow
Probe allocates state, initializes regmap, checks the reversed signature bytes, selects chip ops from match data, optionally reads TUSB320L revision, registers extcon, optionally registers a Type-C port from a `connector` child node, performs an initial state update, resets the chip to default mode, performs another forced update after reset, determines IRQ trigger type from existing IRQ data, and requests the threaded IRQ.

IRQ handling reads `TUSB320_REG9`, ignores it if no interrupt bit is set unless forced, updates extcon state, optionally updates Type-C state, then writes `REG9` back to clear the interrupt. Extcon state maps attached UFP to `EXTCON_USB` and attached DFP to `EXTCON_USB_HOST`, with polarity from cable direction. Type-C state maps DFP/UFP/accessory states to Type-C data role, power role, mode, VCONN role, USB role switch, and detected current.

Mode changes are exposed through Type-C `.port_type_set`. Plain TUSB320 refuses mode changes while attached; TUSB320L disables the CC state machine, writes mode, waits, and re-enables termination. Reset sets mode to follow the PORT pin and triggers I2C soft reset.

## Dependencies
- I2C, regmap, IRQ, extcon provider, Type-C class, Type-C altmode headers, and USB role switch APIs.
- OF match data for `ti,tusb320` or `ti,tusb320l`.
- Optional firmware `connector` child for Type-C class registration and `typec-power-opmode` configuration.

## Integration Points
- Binds as I2C driver `extcon-tusb320` with compatibles `ti,tusb320` and `ti,tusb320l`; registered through `subsys_initcall()`.
- Provides legacy extcon notifications for USB and USB host plus Type-C polarity properties.
- Provides modern Type-C port state and USB role-switch updates when connector firmware is present.
- Uses IRQ trigger type from firmware/irqchip if available, defaulting to falling edge.

## Risks
- `tusb320_typec_remove()` unconditionally releases `role_sw`, unregisters `port`, and puts `connector_fwnode`; if no connector was present, these members must be safe for NULL handling.
- Probe calls `tusb320_typec_remove()` on IRQ request failure even after optional Type-C probe may have returned without registering a port.
- Initial state is read before and after reset; consumers may see transient state if the chip changes during reset.
- Accessory state handling makes best-effort guesses for debug accessories because the hardware does not provide full role semantics.
- Mode changes can fail with `-EBUSY` while attached, so Type-C users must handle refusal.

## Test/Build Signals
- Build requires extcon provider, regmap I2C, Type-C class, USB role switch, and IRQ APIs.
- Runtime signals include signature validation, optional revision logging for TUSB320L, extcon registration, optional Type-C port registration, successful forced state update, reset completion, and IRQ request.
- Test cases should cover signature mismatch, TUSB320 versus TUSB320L mode switching, DFP/UFP attach, detach, polarity, audio accessory, debug accessory DFP/UFP, advertised current configuration, USB role switch updates, interrupt clearing, reset behavior, and missing connector operation.
