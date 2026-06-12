# Research: sources/linux/drivers/block/aoe/aoechr.c

## Purpose
This file exposes the AoE control-plane character devices under `/dev/etherd/*`. It provides user-triggered discovery, interface selection, revalidation, flush control, and a blocking error-message stream.

## Important APIs/Data Structures
- Character minors represented by `struct aoe_chardev` for `err`, `discover`, `interfaces`, `revalidate`, and `flush`.
- Error ring buffer state: `struct ErrMsg emsgs[NMSG]`, `emsgs_head_idx`, `emsgs_tail_idx`, `emsgs_comp`, `emsgs_lock`.
- User-facing operations:
  - `aoechr_write()` dispatches control commands by minor.
  - `aoechr_read()` serves blocking/nonblocking reads from the error ring.
  - `aoechr_error(char *msg)`: global producer API used by other AoE files.
- Helpers `discover()`, `interfaces()`, and `revalidate()`.

## Control Flow
- `aoechr_init()` registers the char major `AOE_MAJOR`, registers the `aoe` device class, and creates one device node per control minor.
- Writes to `/dev/etherd/discover` broadcast an AoE config query via `aoecmd_cfg(0xffff, 0xff)`.
- Writes to `/dev/etherd/interfaces` update the interface allowlist through `set_aoe_iflist()`.
- Writes to `/dev/etherd/revalidate` parse an `eX.Y` device string, reset command-engine state with `aoecmd_cleanslate()`, request fresh config, then repeatedly try to allocate and send an ATA identify packet.
- Writes to `/dev/etherd/flush` delegate to `aoedev_flush()`.
- Reads from `/dev/etherd/err` block until `aoechr_error()` queues a message, unless `O_NDELAY` is set.
- `aoechr_exit()` destroys device nodes, unregisters the class, and unregisters the char major.

## Dependencies
- AoE protocol/control hooks from `aoecmd.c`, `aoedev.c`, and `aoenet.c`.
- Linux character-device registration, completions, and copy_to/from_user helpers.

## Integration Points
- Other AoE files call `aoechr_error()` to report retransmits, unknown responses, and other notable events to userspace.
- The created device nodes become the operational interface for AoE admin tools or manual control.

## Risks
- The error backlog is fixed-size and drops new messages when the tail slot is still occupied.
- `revalidate()` performs a polling loop that may sleep and retry repeatedly; if a device never answers identify, user-triggered revalidation can be slow.
- Control commands are keyed solely by minor number and the write target; misuse is easy if userland writes the wrong string to the wrong node.

## Test/Build Signals
- Runtime build signal is presence of `/dev/etherd/{err,discover,interfaces,revalidate,flush}`.
- Functional tests include triggering discovery, changing interface filters, forcing revalidation of a known device, and reading back asynchronously generated error messages.
