# Research: sources/linux/drivers/char/ppdev.c

## Purpose
Implements `/dev/parport*`, the user-space front end to the kernel parallel-port subsystem. It lets user programs claim a parport device, negotiate IEEE1284 modes, perform data/control/status I/O, wait for interrupts, and tune timeouts.

## Important APIs/Data Structures
- `struct pp_struct`: per-open state including deferred `pardevice`, wait queue, IRQ counter, flags, IEEE1284 state, timeout, and IDA index.
- `pp_read()` / `pp_write()`: buffered data transfer with protocol-specific EPP fast paths.
- `pp_do_ioctl()`: main ioctl dispatcher for claim/release, mode/phase control, register access, negotiation, IRQ handling, and timeout management.
- `register_device()`: deferred registration of a `pardevice` against a chosen parallel port.
- `pp_poll()`: exposes interrupt arrival through `poll/select`.
- `pp_driver`: parport driver used to create and destroy `/dev/parportN` nodes as ports appear.

## Control Flow
- `ppdev_init()` registers the char major, class, and parport driver.
- When a parport appears, `pp_attach()` creates the matching device node; detach destroys it.
- `pp_open()` allocates a `pp_struct` but defers actual parport registration until `PPCLAIM`, so `PPEXCL` can still affect registration flags.
- `PPCLAIM` registers the device if needed, claims the parport, snapshots current IEEE1284 state, installs the requested mode/phase, and enables IRQ reporting.
- Reads/writes require the port to be claimed, use temporary kernel buffers, set blocking or nonblocking parport timeouts, and restore inactivity timeout after transfer.
- `pp_release()` is defensive: it negotiates back to compatibility mode and releases/unregisters the device even if user-space forgot.

## Dependencies
- Depends heavily on the parport subsystem (`parport_find_number`, `parport_register_dev_model`, `parport_claim_or_block`, `parport_negotiate`, `parport_read`, `parport_write`).
- Uses IDA allocation for per-registration indices and a global mutex around ioctl execution.

## Integration Points
- User ABI is `ppdev.h` ioctl-driven and mirrors the parport subsystem closely.
- Device nodes are created dynamically from actual parport enumeration rather than statically.
- IRQ delivery integrates both through `poll()` and the `PPCLRIRQ` / `PPWCTLONIRQ` ioctl paths.

## Risks
- Correct behavior depends on user-space following the claim/release contract; the driver contains cleanup heuristics because applications frequently do not.
- The ioctl surface is large and mode-sensitive, so regressions can break specialized IEEE1284 devices.
- Deferred registration plus exclusive mode is subtle; changing that sequencing would alter ABI-visible semantics.

## Test/Build Signals
- Registered by `module_init(ppdev_init)`.
- Build/runtime require parport support and matching hardware.
- No dedicated tests live in this file; the extensive ioctl table and cleanup fallbacks indicate a mature ABI with compatibility constraints.
