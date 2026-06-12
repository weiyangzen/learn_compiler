# Research: sources/linux/include/uapi/linux/userio.h

## Purpose
`userio.h` defines the userspace ABI for the Linux `userio` driver, which exposes virtual serio device support through `/dev/userio`. It lets a userspace process register a virtual serio port, configure its port type, and send interrupt-like data to the kernel driver.

## Important APIs/Data Structures
The primary data structure is `struct userio_cmd`, a packed two-byte command with `type` and `data` fields. `enum userio_cmd_type` defines `USERIO_CMD_REGISTER`, `USERIO_CMD_SET_PORT_TYPE`, and `USERIO_CMD_SEND_INTERRUPT`. The file explicitly uses packed layout to keep the command ABI consistent across architectures.

## Control Flow
The header has no executable control flow. The intended runtime exchange is command-oriented: userspace writes a `struct userio_cmd` to `/dev/userio`; the driver dispatches behavior from `type`; `data` carries the associated small argument when a command needs one.

## Dependencies
It includes `<linux/types.h>` for fixed-width UAPI integer types. It does not include serio definitions directly, so command payload interpretation is delegated to the driver and the surrounding serio subsystem contract.

## Integration Points
The integration point is the `/dev/userio` character device. Userspace tooling or tests that emulate serio hardware use this header to form binary commands. Kernel-side consumers must parse exactly the packed layout defined here.

## Risks
The main risk is ABI drift: changing field sizes, ordering, packing, or command numeric values would break existing userspace. The `data` byte is intentionally narrow, so future extension cannot safely assume larger inline payloads without a new command format.

## Test/Build Signals
Useful signals are UAPI header compile checks, userspace builds that include the header, and runtime smoke tests that write each command type to `/dev/userio` and observe expected driver responses. A binary layout test should confirm `sizeof(struct userio_cmd) == 2`.
