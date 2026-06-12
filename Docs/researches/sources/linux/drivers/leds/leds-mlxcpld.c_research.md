# Research: sources/linux/drivers/leds/leds-mlxcpld.c

## Purpose
This file implements an older Mellanox board LED driver that accesses CPLD LED registers directly over LPC I/O ports. It selects a board LED profile using DMI information and registers fixed LED class devices with solid and hardware-blink support.

## Important APIs/Data Structures
`struct mlxcpld_led_profile` defines register offset, nibble mask, base color, default brightness, and LED name. `struct mlxcpld_led_pdata` holds the selected profile, LED private data array, platform device, and spinlock. `mlxcpld_led_store_hw()` performs locked read-modify-write of CPLD nibbles through `inb()`/`outb()`. Brightness and blink callbacks map LED class requests to color codes.

## Control Flow
Module init first checks DMI chassis vendor for Mellanox, registers a simple platform device, and probes the platform driver. Probe selects either the default profile or the MSN2100 profile based on DMI product name, initializes the spinlock, and registers each LED from the profile. Default-on LEDs are written to hardware during configuration. Brightness writes select either the base color or off; blink accepts only 3 Hz, 6 Hz, or zero-delay default.

## Dependencies
The driver depends on DMI, LPC I/O port access, platform devices, LED class APIs, spinlocks, and x86-style `inb()`/`outb()` availability. It uses no device-tree or regmap interface.

## Integration Points
Integration is board/DMI driven rather than firmware-node driven. User space sees named Mellanox LEDs such as fan, PSU, status, and UID entries. Hardware state is encoded in nibbles at fixed CPLD LPC offsets under base address `0x2500`.

## Risks
The driver uses a global `mlxcpld_led` pointer and self-created platform device, limiting multi-instance support. It has hard-coded DMI and port assumptions, so loading on mismatched hardware would be unsafe if vendor checks were bypassed. Blink delay support is intentionally narrow and returns `-EINVAL` for unsupported software blink rates. Module exit dereferences `mlxcpld_led`, which assumes init/probe succeeded.

## Test/Build Signals
Build signals include successful compilation on architectures with I/O port access. Runtime signals include module loading only on matching DMI vendor, registered LED class devices from the selected profile, correct nibble updates at CPLD offsets, and blink acceptance for 167 ms or 83 ms on/off delays.
