# Research: sources/linux/drivers/media/pci/cx18/cx18-driver.c

## Purpose
This file is the PCI driver entry point and lifetime manager for cx18 devices. It parses module options, detects cards, initializes hardware and software state, registers streams/subdevices, loads support modules, performs first-open firmware initialization, and tears everything down on removal.

## Important APIs/Data Structures
Key externally visible symbols are `cx18_first_minor`, `cx18_ext_init`, `cx18_msleep_timeout()`, `cx18_read_eeprom()`, and `cx18_init_on_first_open()`. Static helpers manage PCI setup, EEPROM processing, option parsing, stream buffer sizing, workqueue creation, subdevice registration, and cleanup. The file owns the `pci_driver` and module init/exit functions.

## Control Flow
Module load validates parameters and registers the PCI driver. Probe allocates `struct cx18`, registers `v4l2_device`, processes card/options, initializes locks/control handler/VBI state/work orders, enables PCI/MMIO, initializes power/memory/SCB/GPIO, probes A/V decoder, initializes I2C, optionally refines card detection from EEPROM, requests IRQ, configures tuner/radio/standard, registers subdevices and streams, and schedules cx18-alsa loading. First open loads CPU/APU firmware twice, normalizes APU audio state, loads A/V decoder firmware, and sets initial input/standard/frequency. Remove stops captures, disables IRQ sources, cancels work, halts firmware, unregisters streams/I2C/IRQ/MMIO/V4L2, and frees allocations.

## Dependencies
It depends on nearly every local subsystem: IO, cards, I2C, IRQ, GPIO, firmware, queues, streams, A/V, SCB, mailbox, ioctl, and controls. It also depends on PCI, V4L2, DMA mask setup, firmware-side module loading, and `tveeprom`.

## Integration Points
This file coordinates the whole subset. Card data drives DDR/GPIO/I2C setup, mailbox/IRQ paths are enabled during firmware init, ioctl/fileops use state initialized here, and DVB/ALSA support attaches through streams and extension hooks.

## Risks
Probe has many ordered hardware dependencies and cleanup labels; incorrect ordering can leak resources or leave chips active. First-open firmware retries mask transient failures but set permanent failed state on repeated errors. Module option arrays limit instances and can override autodetection unsafely.

## Test/Build Signals
Build validates module params, PCI/V4L2 APIs, and local subsystem prototypes. Runtime success logs include initialization, card detection, revision, stream registration, and first-open firmware load. Failure paths log specific errors for PCI enable, MMIO mapping, I2C, IRQ, streams, or firmware.
