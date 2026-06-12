# Research: sources/linux/drivers/usb/storage/realtek_cr.c

## Purpose
`realtek_cr.c` is a usb-storage subdriver for Realtek USB card readers. It augments normal mass-storage behavior with Realtek vendor commands for status, memory/register access, auto-delink configuration, firmware quirks, and optional autosuspend handling.

## Important APIs/Data Structures
- Module parameters `auto_delink_en`, `ss_en`, and `ss_delay` control software auto-delink and selective suspend behavior.
- `enum RTS51X_STAT` models internal runtime state such as init, run, idle, and selective-suspend states.
- `struct rts51x_status` holds per-LUN status fields read from the device, including VID/PID, firmware version, card type, flags, and function bytes.
- `struct rts51x_chip` is stored in `us->extra` and owns max LUN, status array, ready bitmap, flags, state, timer, power state, and backup protocol handler.
- `rts51x_bulk_transport()` and `rts51x_bulk_transport_special()` implement vendor command transport using Bulk-Only CBW/CSW wrappers.

## Control Flow
- `realtek_cr_probe()` uses `usb_stor_probe1()` and `usb_stor_probe2()`; the unusual-device init hook calls `init_realtek_cr()`.
- `init_realtek_cr()` allocates `struct rts51x_chip`, gets max LUN, allocates per-LUN status, reads status for each LUN, decides auto-delink support from PID/firmware/function bits, optionally configures autosuspend, and configures auto-delink after power-on.
- Vendor helpers read/write memory, read card-reader status, enable oscillator bits, and apply auto-delink configuration before suspend and after resume.
- With autosuspend enabled, `realtek_cr_autosuspend_setup()` backs up the original protocol handler and replaces it with `rts51x_invoke_transport()`.
- `rts51x_invoke_transport()` treats real data commands as working SCSI, wakes the interface if needed, delegates to the original protocol handler, tracks LUN readiness from `TEST_UNIT_READY`, and synthesizes selected responses while in selective suspend.
- PM callbacks run Realtek-specific power-down/power-up configuration around USB interface suspend/resume.

## Dependencies
- Uses usb-storage bulk pipes, CBW/CSW definitions, probe framework, and normal protocol handler wiring.
- Uses Linux PM runtime/autosuspend APIs and timers when `CONFIG_REALTEK_AUTOPM` is enabled.
- Uses SCSI opcodes and sense-buffer conventions for special `TEST_UNIT_READY` and `ALLOW_MEDIUM_REMOVAL` handling.
- Uses kernel allocation and little-endian conversion helpers.

## Integration Points
- The driver is registered with a usb-storage host template and Realtek unusual-device table.
- `us->extra` carries Realtek chip state and destructor-managed resources.
- It can wrap the existing usb-storage protocol handler rather than replacing the core transport entirely.
- Suspend/resume callbacks are Realtek-specific instead of directly using the generic usb-storage PM callbacks.

## Risks
- Vendor command transport reuses `us->iobuf` for CBW and CSW, so command serialization assumptions are important.
- Autosuspend state changes depend on timer callbacks, interface usage counts, and synthetic SCSI responses; races or incorrect power counts can affect media visibility.
- Auto-delink support is inferred from firmware/PID/status bits and may be wrong for unrecognized variants.
- `rts51x_bulk_transport_special()` returns the raw `usb_bulk_msg()` result rather than usb-storage transport status, which makes callers sensitive to return-code conventions.

## Test/Build Signals
- Build signals include conditional PM/autosuspend sections compiling under relevant config options and successful expansion of `unusual_realtek.h`.
- Runtime debug output reports max LUN, status lengths, state transitions, memory accesses, and auto-delink configuration.
- Tests should cover probe/init over multiple LUN counts, status parsing, auto-delink enable/disable, suspend/resume, selective-suspend synthetic command paths, and normal read/write delegation through the backed-up protocol handler.
