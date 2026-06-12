# Research: sources/linux/drivers/sbus/char/display7seg.c

## Purpose
Implements the `/dev/d7s` misc driver for the 7-segment display and alarm/decimal/flip register on Sun CP1400/CP1500-style systems.

## Important APIs/Data Structures
`struct d7s` stores the mapped one-byte register block and OBP default flip state. File operations are `d7s_open`, `d7s_release`, and `d7s_ioctl`. Supported ioctls are `D7SIOCWR`, `D7SIOCRD`, and `D7SIOCTM` from `asm/display7seg.h`. The `sol_compat` module parameter preserves Solaris-compatible behavior.

## Control Flow
Probe maps the display register, registers a misc device at `D7S_MINOR`, reads `/options` property `d7s-flipped?`, programs the initial flip bit, and stores the singleton device. Open increments an atomic user count. Ioctls read, write, or toggle the register under `d7s_mutex`, with optional Solaris compatibility masking of the flip bit. Release restores the OBP flip default when the last user closes and compatibility mode is off.

## Dependencies
Depends on OF platform devices, one-byte MMIO access, miscdevice registration, user-copy helpers, `asm/display7seg.h`, and the fixed misc minor.

## Integration Points
The OF match table binds nodes named `display7seg`. User space interacts through `/dev/d7s` ioctls, while firmware provides the default display orientation through `/options`.

## Risks
The driver is singleton-only through global `d7s_device`. The remove path appears to restore the OBP flip state only when `sol_compat` is true, while comments describe the non-compat behavior as default-restoring. Ioctl writes can change all display bits except compatibility-masked flip state.

## Test/Build Signals
Build with `CONFIG_DISPLAY7SEG`. Runtime tests should verify misc registration, OBP flip default application, read/write/toggle ioctls, last-close restoration behavior, `sol_compat` behavior, and clean iounmap/misc deregistration.
