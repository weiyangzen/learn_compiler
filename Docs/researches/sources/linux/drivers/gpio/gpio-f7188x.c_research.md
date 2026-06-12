# Research: sources/linux/drivers/gpio/gpio-f7188x.c

## Purpose
GPIO driver for Fintek and Nuvoton Super-I/O chips. It detects supported chips at legacy Super-I/O configuration ports and registers one gpiochip per GPIO bank.

## Important APIs and Data Structures
`enum chips` lists supported devices. `struct f7188x_sio` stores config port, logical device, and chip type. `struct f7188x_gpio_bank` describes each bank's gpiochip and register base. Static bank arrays encode per-chip bank sizes and register addresses.

## Control Flow
Module init probes Super-I/O ports `0x2e` and `0x4e`, unlocks config space, reads device and manufacturer IDs, selects the GPIO logical device, then registers a platform driver and synthetic platform device. Probe selects the bank array by chip type and registers each bank. GPIO callbacks enter Super-I/O config mode, select the GPIO logical device, perform register reads/writes, and exit. Nuvoton direction and data semantics are handled by helper predicates.

## Dependencies
Depends on I/O port access, Super-I/O config conventions, platform-device self-registration, GPIO core, and pinconf drive-open-drain/push-pull parameters.

## Integration Points
Driver name is `gpio-f7188x`. There is no firmware match table; discovery is by fixed I/O ports and hard-coded IDs.

## Risks
Super-I/O access is serialized only by `request_muxed_region()` around each operation. Static bank templates are reused and patched with parent/data at probe. Direction polarity and data register layout differ for NCT6126D. Unsupported or misidentified chips are rejected during init, so the driver may not load on unknown revisions.

## Test and Build Signals
Build requires GPIO and I/O port support. Runtime tests should cover detection at both ports, every supported bank layout, direction inversion for NCT6126D, input/output reads, set, and drive mode pinconf.
