# Research: sources/linux/drivers/net/phy/sfp.c

## Purpose
This file implements the SFP/SFF socket platform driver. It controls module GPIOs, reads EEPROM over I2C/SMBus, applies module quirks, manages high-power modules, probes optional on-module PHYs over MDIO-over-I2C, exposes module EEPROM and hwmon data, and runs the state machines that coordinate module, upstream-device, and link/fault states.

## Important APIs and data structures
`struct sfp` is the central socket object. It stores device and I2C handles, optional I2C-backed MDIO bus, `sfp_bus`, detected module PHY, socket type data, GPIO descriptors/IRQs, state masks, delayed works, state-machine state, EEPROM ID, power/rate-select metadata, MDIO protocol, quirk pointer, and optional hwmon/debugfs state.

`struct sff_data` distinguishes SFF and SFP socket capabilities and module support checks. `sfp_module_ops` implements the `struct sfp_socket_ops` callbacks consumed by `sfp-bus.c`.

Key helper groups cover GPIO state (`sfp_gpio_get_state()`, `sfp_gpio_set_state()`), soft status/control bits over A2h (`sfp_soft_*`), I2C/SMBus access, EEPROM checksum and quirk lookup, hwmon registration and sensor reads, MDIO-over-I2C creation/probing, and state-machine transitions.

## Control flow
Probe allocates `struct sfp`, gets the referenced I2C adapter, obtains optional GPIOs, initializes TX_DISABLE, reads initial state, starts insert handling if a module is already present, registers GPIO IRQs or falls back to polling, warns if no TX_DISABLE pin exists, registers the socket with `sfp_register_socket()`, and creates debugfs state if enabled.

GPIO IRQs and polling both call `sfp_check_state()`. That function reads hardware and optional soft state, detects present/LOS/TX_FAULT changes, updates output bits, then dispatches SFP events under RTNL and `sm_mutex`.

There are three coordinated state machines. `sfp_sm_device()` tracks upstream attach/detach/up/down. `sfp_sm_module()` handles insertion, serial-bus settle delay, EEPROM probing with retry windows, checksum validation, quirk application, module capability notification, high-power mode enablement, and removal cleanup. `sfp_sm_main()` controls TX enablement, module startup wait, TX_FAULT recovery, optional MDIO bus creation and PHY probing, upstream module start/stop, LOS-driven link up/down, and persistent fault disablement.

EEPROM probing reads the base and extended structures from address 0x50, detects modules requiring byte-at-a-time reads, handles Cotsworks fixups/checksum exceptions, detects SFF-8472 A2 support, parses module power and rate-select behavior, chooses MDIO protocol for copper modules, and applies vendor/part quirks.

## Dependencies
The file depends on platform-driver infrastructure, GPIO descriptors and IRQs, I2C/SMBus, `mdio-i2c`, phylib, SFP/SFF EEPROM definitions, delayed workqueues, RTNL locking, hwmon, debugfs, and the socket/bus declarations in `sfp.h`.

## Integration points
It registers as platform driver `sfp` for `sff,sff` and `sff,sfp` device-tree compatibles. It integrates with `sfp-bus.c` through `sfp_register_socket()` and `sfp_module_ops`. It integrates with phylib by registering detected module PHYs and marking them as SFP module PHYs. It integrates with ethtool through module info, EEPROM, paged EEPROM, and hwmon sensor reporting.

## Risks
Module hardware is inconsistent, so EEPROM reads, checksums, LOS/TX_FAULT polarity, rate-select semantics, and MDIO protocols are quirk-heavy. State transitions combine RTNL, `sm_mutex`, `st_mutex`, IRQs, polling, and delayed work; lock ordering and cancellation are important. High-power handling must avoid enabling unsupported module power levels. Modules without TX_DISABLE can remain optically active. SMBus-only adapters disable or weaken features needing atomic multi-byte reads.

## Test and build signals
Build signals include successful compilation with I2C, GPIO, phylib, optional HWMON, and optional DEBUG_FS. Runtime signals include module insertion/removal detection, EEPROM checksum logs, correct ethtool EEPROM output, high-power module negotiation, link up/down on LOS changes, TX_FAULT recovery and disablement after repeated faults, successful copper SFP PHY registration, hwmon sensor registration on DDM modules, and clean remove/shutdown with no delayed-work leaks.
