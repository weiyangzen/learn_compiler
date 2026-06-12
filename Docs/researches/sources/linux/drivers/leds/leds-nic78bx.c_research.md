# Research: sources/linux/drivers/leds/leds-nic78bx.c

## Purpose
This file implements National Instruments PXI user LED support for NIC78Bx ACPI devices. It exposes four binary LED class devices backed by an I/O port register with a lock/unlock companion register.

## Important APIs/Data Structures
`struct nic78bx_led_data` stores the I/O base, spinlock, and platform device. `struct nic78bx_led` describes one LED bit, its color-pair mask, shared data pointer, and LED classdev. The static `nic78bx_leds[]` array defines green/yellow LEDs for user1 and user2. `lock_led_reg_action()` relocks the LED register when managed resources unwind.

## Control Flow
Probe validates an I/O resource of at least two bytes, reserves it, registers a managed cleanup action to lock the LED register, registers four LED class devices, and finally writes the unlock value. Brightness writes read the port, clear the paired color mask when enabling a color, set or clear the selected bit, and write the port under a spinlock. Brightness_get reads the same register.

## Dependencies
The driver depends on ACPI matching (`NIC78B3`), platform I/O resources, `inb()`/`outb()`, managed region reservation, spinlocks, and LED class APIs.

## Integration Points
The ACPI platform device supplies the I/O resource. User space sees fixed names `nilrt:green:user1`, `nilrt:yellow:user1`, `nilrt:green:user2`, and `nilrt:yellow:user2`. The register lock is controlled through `io_base + 1`.

## Risks
The driver unlocks the LED register only after LED class devices are registered; if LED operations occurred before the final unlock, writes could be ineffective. Enabling one color clears its pair mask, so user1/user2 are mutually exclusive green/yellow by design. I/O-port access is platform-specific and must not bind to incorrect resources.

## Test/Build Signals
Build signals include ACPI, I/O port, and LED class support. Runtime signals include successful I/O region reservation, four registered LEDs, register unlock after probe, correct readback through brightness_get, and relocking on driver cleanup.
