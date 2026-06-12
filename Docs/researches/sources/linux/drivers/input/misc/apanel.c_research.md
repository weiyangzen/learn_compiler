# Research: sources/linux/drivers/input/misc/apanel.c

## Purpose
This file implements the Fujitsu Lifebook Application Panel input driver. It discovers panel capabilities by scanning a BIOS signature, registers an SMBus/I2C client driver for the panel controller, polls application and CD buttons, and optionally exposes a mail LED.

## Important APIs and Data Structures
`enum apanel_devid` and `enum apanel_chip` describe BIOS-discovered device roles and controller variants. The global `device_chip[]` records which functions exist.

`struct apanel` stores the input device, I2C client, keymap, key count, and optional `led_classdev`. `apanel_keymap` maps panel bit positions to Linux keys such as `KEY_MAIL`, `KEY_WWW`, media controls, and programmable keys.

Important functions are `apanel_init()`, `bios_signature()`, `apanel_probe()`, `apanel_poll()`, `mail_led_set()`, and `apanel_shutdown()`.

## Control Flow
Module init maps the BIOS area at `0xF0000`, searches for `FJKEYINF`, parses four-byte device entries, fills `device_chip[]`, and adds the I2C driver if any supported input device was reported. Probe clears the panel latch, creates a polled input device, installs the keymap, sets a poll interval of one second, and registers an LED class device when BIOS data says an LED exists.

Polling reads a word from SMBus command 0 or 8 depending on chip type, writes zero back to clear the latch, and emits press-and-release events for all set bits. Shutdown turns the mail LED off when present.

## Dependencies
The driver depends on I2C/SMBus word accesses, input polling, LED class support, BIOS memory mapping, and DMI/module alias matching for Fujitsu Lifebook systems.

## Integration Points
The BIOS signature and parsed SMBus slave address gate whether the I2C driver is registered. Userspace receives a `Fujitsu Application Panel buttons` input device and, when available, a `mail:blue` LED.

## Risks
The BIOS parser supports only one SMBus slave address and skips additional addresses. Polling ignores SMBus read errors, which avoids noisy ACPI conflicts but can hide real bus failures. The global `device_chip[]` means only one discovered panel configuration is supported per module instance.

## Test and Build Signals
Build requires I2C, input polling, LED, and I/O memory helpers. Runtime signals include successful BIOS signature detection, I2C driver registration, key events for application/CD buttons, latch clearing after reads, LED on/off writes to command `0x10`, and LED shutdown on system poweroff.
