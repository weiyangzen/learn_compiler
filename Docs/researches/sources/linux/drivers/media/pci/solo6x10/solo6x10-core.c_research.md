# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-core.c

## Purpose
This file is the PCI core and subsystem orchestrator for Softlogic/Bluecherry SOLO6010/SOLO6110 capture cards. It handles module parameters, PCI probe/remove, clock/timer setup, IRQ dispatch, sysfs diagnostics, EEPROM sysfs access, and ordered initialization/teardown of driver subsystems.

## Important APIs/data structures
- `solo_pci_probe()` and `solo_pci_remove()` are PCI lifecycle callbacks.
- `solo_isr()` acknowledges and dispatches PCI error, P2M DMA, I2C, video input, encoder, and G.723 interrupts.
- `free_solo_dev()` tears down subdevices and PCI/V4L2 state.
- Sysfs handlers expose EEPROM, P2M timeout statistics/configuration, SDRAM size/content, decoder counts, input map, capture intervals, and SDRAM memory layout.
- `solo_id_table` maps Softlogic and Bluecherry PCI IDs to `SOLO_DEV_6010` or `SOLO_DEV_6110`.

## Control flow
Probe allocates `solo_dev`, registers a V4L2 device, enables PCI, maps BAR0 with devres, detects channel count from chip option, disables interrupts, configures clocks/PLL/timer, requests shared IRQ, initializes I2C, DMA, watchdog, then initializes P2M, display, GPIO, TW28 decoders, V4L2 live capture, encoder hardware, V4L2 encoder nodes, G.723 audio, and sysfs. On failure, `free_solo_dev()` unwinds based on initialized state. Remove resolves `solo_dev` from the V4L2 device stored as PCI drvdata and calls the same cleanup.

## Dependencies
This file depends on kernel PCI, IRQ, V4L2, sysfs, timekeeping, and internal SOLO headers. It calls numerous companion modules: I2C, P2M, display, GPIO, TW28, V4L2, encoder, V4L2 encoder, G.723, and EEPROM.

## Integration points
The IRQ dispatcher is the central runtime integration point for unlisted companion modules. Sysfs exposes low-level diagnostics useful for all subsystems. EEPROM sysfs uses `solo6x10-eeprom.c`; display and encoder init use the listed display/encoder configuration files.

## Risks
`free_solo_dev()` calls many exit routines whenever `reg_base` exists, even if a later init stage failed before all subsystems initialized; those exits must tolerate partial initialization. EEPROM sysfs write can alter card identity/calibration data and is intentionally limited unless `full_eeprom` is set. Sysfs show handlers use `sprintf()` into one buffer and assume output stays within sysfs limits. IRQ dispatch relies on helper ISRs clearing their own secondary state after top-level ack.

## Test/build signals
Build requires all Makefile-listed objects. Runtime success includes probe logs, V4L2 device registration, video/encoder/audio nodes, sysfs device `solo6010-*` or `solo6110-*`, and stable IRQ handling. Tests should cover each PCI ID class, 4/8/16-channel detection, sysfs reads, EEPROM guarded writes, P2M timeout tuning, and remove after partial probe failure.
