# Research: sources/linux/drivers/input/gameport/lightning.c

## Purpose

`lightning.c` supports PDPI Lightning 4 ISA gamecards. It detects up to two cards at the shared I/O port, creates up to eight gameport instances, provides cooked reads, and handles calibration commands.

## Important APIs/Data Structures

- `struct l4` stores the `gameport` pointer and logical port number.
- `l4_ports[8]` tracks four ports per possible primary or secondary card.
- Hardware constants define command bytes, select bytes, busy bit, timeout, and expected device id.
- `l4_cooked_read()` reads axes and buttons through the card's digital protocol.
- `l4_calibrate()`, `l4_getcal()`, and `l4_setcal()` manage per-port calibration values.
- `l4_init()` and `l4_exit()` are module entry/exit points.

## Control Flow

Module init reserves I/O port `0x201`, probes card numbers 0 and 1 with `l4_add_card()`, and fails if none respond. Card probing selects analog and digital pages, sends `L4_CMD_ID`, validates the returned selector and `L4_ID`, reads a revision, creates four `gameport` objects with `l4_create_ports()`, optionally initializes calibration, and registers each port.

Consumers open port 0 in raw or cooked mode, while nonzero logical ports require cooked mode. Cooked reads select the card and port, read a status byte, then conditionally read up to four axis bytes and a button nibble. Calibration reads current calibration, scales axes to fit the card's 8-bit range, writes adjusted calibration, and clamps invalid/overrange axes.

Exit restores default calibration values, unregisters any registered ports, selects analog mode, and releases the I/O region.

## Dependencies

The driver depends on ISA-style I/O port access, `request_region()`, delay/timing loops, module init/exit, and the generic gameport core. Kconfig restricts it to ISA-capable builds.

## Integration Points

The registered gameports feed generic gameport protocol or joystick drivers. The cooked-read and calibrate callbacks are consumed through `gameport_open()` and gameport clients. The single I/O port is shared across all logical ports, so registration exposes multiple logical devices over one hardware command channel.

## Risks

Busy-wait timeouts are small and hardware-specific; slow hardware can appear absent. All logical ports share global I/O state, so concurrent access depends on higher-level serialization. Calibration writes can change device behavior persistently during module lifetime. Error cleanup during partial port creation must avoid leaking allocated gameports.

## Test/Build Signals

Build signals include `CONFIG_GAMEPORT_L4` compiling `lightning.o`. Runtime signals include successful reservation of `0x201`, detection log for primary or secondary cards, registration of up to eight `PDPI Lightning 4` gameports, cooked reads returning axes/buttons, and unregister restoring calibration on module removal.
