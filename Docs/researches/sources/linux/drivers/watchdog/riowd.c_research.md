# Research: sources/linux/drivers/watchdog/riowd.c

## Purpose
This SPARC/Sun RIO driver exposes the watchdog inside a NatSemi Super I/O power-management logical device. It uses the classic miscdevice watchdog ABI and writes indexed Super I/O registers over a two-byte MMIO region.

## Important APIs/Data Structures
- `struct riowd` stores mapped register base and a spinlock for indexed access.
- Global `riowd_device` points to the single supported instance.
- `WDTO_INDEX` is the watchdog timeout register, encoded in minutes.
- `riowd_writereg()` serializes index/data writes.
- `riowd_fops` implements open/write/ioctl/release for `/dev/watchdog`.

## Control Flow
Probe ensures only one device, allocates state, maps two bytes from OF resource 0, stores the global pointer before registering the miscdevice, and logs the timeout. `WDIOC_KEEPALIVE` and writes reload the timeout register. `WDIOC_SETOPTIONS` writes zero to disable or the timeout value to enable. `WDIOC_SETTIMEOUT` accepts seconds from 60 to 255 minutes, rounds up to minutes, writes the register, and returns the rounded seconds value. Remove deregisters and unmaps.

## Dependencies
- OF platform device with `.name = "pmc"` match and a two-byte resource.
- SPARC OF mapping helpers `of_ioremap()` and `of_iounmap()`.
- Miscdevice watchdog ABI.

## Integration Points
The watchdog appears as `/dev/watchdog` via `misc_register()`. It does not use watchdog core, does not enforce single-open in its file operations, and does not implement magic close. It depends on the platform's BBC reset wiring rather than handling interrupts.

## Risks
- Global singleton state and no open exclusion can allow multiple users to race timeout changes and keepalives.
- Timeout granularity is minutes; API seconds are rounded up.
- The watchdog generates no interrupts, so timeout/reset diagnosis is limited.
- Register access uses index/data pairs protected by a spinlock; any unprotected external access could corrupt transactions.

## Test/Build Signals
Build requires OF/platform support for the target architecture and miscdevice/watchdog headers. Runtime checks should verify register mapping, timeout rounding, enable/disable ioctls, keepalive writes, and remove cleanup on Sun RIO hardware.
