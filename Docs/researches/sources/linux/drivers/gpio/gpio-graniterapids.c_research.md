# Research: sources/linux/drivers/gpio/gpio-graniterapids.c

## Purpose
Intel Granite Rapids-D vGPIO ACPI platform driver exposing 128 virtual GPIO pads with shared IRQ handling and suspend/resume pad configuration backup.

## Important APIs and Data Structures
`struct gnr_gpio` contains gpiochip, register base, pad configuration base, read-only bitmap, raw spinlock, and optional flexible-array pad backup. Pad configuration bits control host ownership, RX/TX disable/state, interrupt select, and interrupt trigger mode.

## Control Flow
Probe maps the register resource, reads `PADBAR` to locate pad config space, requests a shared non-threaded parent IRQ, initializes read-only bits from lock registers, copies a static gpiochip template, configures a gpio irqchip with no parent handler, and registers the chip. GPIO request checks host ownership. Set/direction/type updates call `gnr_gpio_configure_line()`, which rejects read-only pins and writes pad config under raw spinlock. Parent IRQ handler scans four status/enable register groups and dispatches enabled child IRQs. Suspend backs up writable pads; resume restores them.

## Dependencies
Depends on ACPI match `INTC1109`, platform MMIO/IRQ resources, raw spinlocks, bitmap helpers, GPIO core, IRQ core, and PM sleep.

## Integration Points
Platform driver name is `gpio-graniterapids`. IRQ support is direct requested parent IRQ plus gpiochip domain dispatch, not a chained parent handler.

## Risks
Only rising-edge and high-level interrupts are supported; falling and low-level are rejected. IRQ use requires nonzero INTSEL in pad config. Read-only pads reject configuration changes but can still be read. Pad base is hardware-provided via `PADBAR`, so invalid firmware/hardware values would redirect all pad accesses.

## Test and Build Signals
Build requires ACPI, GPIO, IRQ, bitmap, and PM support. Runtime tests should cover host-owned request checks, read-only rejection, direction and value changes, IRQ type restrictions, shared IRQ demux, and suspend/resume pad restore.
