# Research: sources/linux/drivers/pinctrl/pinctrl-tb10x.c

## Purpose

`pinctrl-tb10x.c` implements the Abilis Systems TB10x I/O mux pinctrl driver. It models a fixed set of pins and function groups, parses requested functions from Device Tree, and writes a compact port configuration register while preventing conflicts between mutually exclusive port modes and GPIO users.

## Important APIs and Data Structures

- `tb10x_pins[]` is the fixed pin descriptor table covering TB10x GPIO-numbered pins plus extra GPIO-only pins beyond `TB10X_GPIOS`.
- `struct tb10x_pinfuncgrp` describes a static pin group: name, pins, pin count, port index, mux mode, and whether the group is GPIO-only.
- `tb10x_pingroups[]` is the static database of all supported peripheral and GPIO groups.
- `struct tb10x_of_pinfunc` stores runtime function names and their single group name from DT.
- `struct tb10x_port` tracks the current mode and reference count for each muxed port.
- `struct tb10x_pinctrl` stores MMIO base, pinctrl device, static group database, runtime function list, mutex, per-port state, and a bitmap of pins currently requested as GPIO.
- `tb10x_pinctrl_ops`, `tb10x_pinmux_ops`, and `tb10x_pindesc` register with the pinctrl core.

## Control Flow

Probe requires an OF node, allocates state with a flexible array sized to child count, maps the single MMIO resource, records the static group database, snapshots each port's current mux mode from hardware, scans DT children for `abilis,function`, records runtime function/group pairs, and registers the pinctrl descriptor.

DT map creation reads `abilis,function` from a pinctrl state node and emits one mux map where the DT node name is the group and the property value is the function.

Function APIs are minimal: each runtime function has exactly one group. Group APIs expose entries from `tb10x_pingroups[]`.

Mux setting checks that a requested group with a real port is compatible with the current port mode and with any GPIO pins already requested. If compatible, it writes the port mode via `tb10x_pinctrl_set_config()` and increments that port's reference count.

GPIO request scans all static groups to locate the requested pin, discover a matching GPIO-only port/mode if present, and reject conflicts with already active non-GPIO functions on the same port. Accepted GPIOs are recorded in the bitmap and may program the port into GPIO mode if no active function owns it. GPIO free clears the bitmap.

## Dependencies

- Platform MMIO resource mapping and 32-bit `ioread32`/`iowrite32`.
- Linux pinctrl and pinmux core plus pinctrl utility map helpers.
- Device Tree child nodes with `abilis,function` properties.
- Kernel bitmap and mutex helpers.

## Integration Points

- Platform compatible is `abilis,tb10x-iomux`.
- DT consumers name groups by child node name and select a function through `abilis,function`.
- GPIO controllers are external to this file; this driver only participates through pinmux `gpio_request_enable` and `gpio_disable_free`.
- The hardware integration point is a single port-configuration register with two bits per port.

## Risks

- Port reference counts are incremented on `set_mux()` but there is no matching pinmux disable path, so long-lived configurations assume normal pinctrl state ownership rather than dynamic release.
- Conflict detection depends on the static group table accurately listing every pin that conflicts on each port.
- Runtime functions are derived only from DT children with `abilis,function`; missing or misspelled properties silently reduce the available function count.
- The MMIO base is typed as `void *` rather than `void __iomem *`, which weakens sparse/static checking.
- Register updates are read-modify-write under the driver mutex but not a raw spinlock; this is appropriate for pinctrl calls but assumes no interrupt-time writer exists.

## Test and Build Signals

- Build signals are platform driver, pinctrl utility mapping, bitmap, and MMIO API coverage.
- Probe testing should confirm initial hardware port modes are preserved until a port with zero users is reconfigured.
- DT tests should verify `abilis,function` parsing, function/group name matching, and error handling for missing properties.
- Functional tests should cover two functions sharing a compatible port mode, incompatible mode rejection, GPIO/function conflict rejection, and GPIO-only mode programming.
