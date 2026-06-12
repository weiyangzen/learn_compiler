# Research: sources/linux/drivers/usb/typec/tipd/core.c

## Purpose
This file implements the I2C driver for TI TPS6598x-family USB Type-C and USB Power Delivery controllers, with variant support for generic TPS6598x, TPS25750, and Apple CD321x controllers. It bridges controller registers and 4CC commands into Linux Type-C port state, USB role switching, alternate mode muxing, power-supply reporting, firmware patch loading, interrupt handling, polling fallback, and suspend/resume behavior.

## Important APIs and Data Structures
The central state is `struct tps6598x`, which stores the device, regmap, lock, Type-C port, partner, role switch, power-supply descriptor, cached status registers, delayed polling work, and variant `struct tipd_data`. `struct tipd_data` is the variant vtable: IRQ handler, interrupt mask, structure size, port registration hooks, trace hooks, patch/init/reset hooks, data-status reader, and connect handler. CD321x extends the base object with `struct cd321x`, adding DP/TBT/USB4 status blocks, port altmodes, a Type-C mux, debounce work, and cached partner identity.

Important exported-to-subsystem interactions include `typec_register_port()`, `typec_register_partner()`, `typec_port_register_altmode()`, `typec_mux_set()`, `usb_role_switch_set_role()`, and `devm_power_supply_register()`. Hardware access is concentrated in `tps6598x_block_read()`, `tps6598x_block_write()`, typed read/write helpers, and `tps6598x_exec_cmd_tmo()` for 4CC command execution.

## Control Flow
Probe allocates the variant-sized state, initializes regmap, optionally deasserts reset, validates VID except for TPS25750, selects SMBus/I2C framing mode, switches CD321x power state to S0, verifies controller mode, and applies patch/init if the controller is in `PTCH`. It then enables interrupts, reads initial status, obtains the connector fwnode and USB role switch, registers a power supply, registers a Type-C port through the variant hook, initializes an already-present partner if needed, and finally installs a threaded IRQ or starts polling.

Generic TPS6598x interrupts read event registers, clear them, refresh status/power/data registers as indicated, and handle plug events. TPS25750 uses a slightly different 11-byte interrupt-event layout and also updates partner state when role bits change independently. CD321x uses Apple interrupt bits, reads additional DP/TBT/USB4 status registers, snapshots state, and schedules delayed debounce work. The CD321x worker reconciles partner registration, mux state, Type-C roles, orientation, power mode, and USB role switching.

Firmware update paths are split by variant. Generic TPS6598x uses `PTCs`, repeated `PTCd`, and `PTCc` commands. TPS25750 uses PBM burst mode, a DT-provided `patch-address`, direct I2C writes to the patch slave address, `PBMc`, application-mode polling, and optional dead-battery flag clearing.

## Dependencies
The file depends on I2C, regmap, GPIO, firmware loading, Type-C class, Type-C alternate-mode helpers, Type-C mux, USB role switch, power supply, workqueues, interrupts, OF/ACPI fwnodes, and the local `tps6598x.h` and `trace.h` definitions.

## Integration Points
The `of_device_id` table binds `ti,tps6598x`, `apple,cd321x`, and `ti,tps25750` to different `tipd_data` instances. Type-C integration happens through `tps6598x_ops` for data and power role swaps. Device tree integration relies on a `connector` child node, optional `reset` GPIO, optional `wakeup-source`, optional `firmware-name`, and for TPS25750 a named patch address in `reg-names`.

## Risks
Command sequencing is timing-sensitive: `CMD1` busy checks, invalid command values, firmware patch delays, and polling timeouts all affect probe and resume. CD321x stores mux data structures on the worker stack and must clear `state.data` after `typec_mux_set()`. Error paths must unwind port, altmode, role-switch, interrupt mask, and patch state without leaving the controller in an unexpected mode. Interrupt clearing differs across variants, so a wrong event length or mask could lose notifications.

## Test and Build Signals
Build coverage comes from the TIPD driver object and its optional tracing support. Runtime signals include successful probe logs, tracepoints for IRQ/status/power/data status, Type-C partner and role changes under `/sys/class/typec`, power-supply updates, firmware update success/failure messages, and polling fallback logs when no IRQ is present. Suspend/resume should be tested both with wake IRQs and with reset-GPIO/polling paths.
