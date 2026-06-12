# Research: sources/linux/drivers/input/mouse/sermouse.c

## Purpose

`sermouse.c` is the Linux serial mouse serio driver. It supports Mouse Systems/Sun and Microsoft/Logitech serial mouse protocol variants, decodes incoming RS-232 byte streams, and reports relative motion, wheel, and button events through the input subsystem.

## Important APIs/Data Structures

- `struct sermouse` stores the input device, byte buffer, packet byte count, serio protocol type, last-byte timestamp, and physical path.
- `sermouse_process_msc()` handles Mouse Systems and Sun protocol streams.
- `sermouse_process_ms()` handles Microsoft, Logitech M+, MZ, MZ+, and MZ++ streams.
- `sermouse_interrupt()` resets packet state after idle gaps and dispatches bytes to the appropriate decoder.
- `sermouse_connect()` allocates/configures input and opens serio; `sermouse_disconnect()` tears it down.
- `sermouse_serio_ids[]` matches RS-232 serio protocols.

## Control Flow

The serio core calls connect for matching RS-232 ports. Connect creates driver/input state, names the input device from the protocol table, derives capabilities from `serio->id.extra`, stores driver data, opens the serio port, and registers input. Each interrupt checks for a timeout gap longer than `HZ/10`, updates the last timestamp, and dispatches by protocol family. MSC/Sun processing syncs after each byte and uses prediction to split deltas. Microsoft-family processing resynchronizes on header bit `0x40`, decodes 3-byte base packets, promotes plain MS to MP when extension data arrives, and handles wheel/side/extra/hwheel data for MZ/MZ++ variants. Disconnect closes serio, unregisters input, and frees state.

## Dependencies

The file depends on serio, input, interrupt handling, jiffies/time helpers, module infrastructure, and slab allocation. It uses protocol constants such as `SERIO_MS`, `SERIO_MZPP`, and `SERIO_RS232` from serio headers.

## Integration Points

This is independent of psmouse and integrates directly with the serio bus via `module_serio_driver()`. Input capabilities are based on serio protocol and extra feature bits supplied by lower serial probing/line-discipline code.

## Risks

Serial protocols are timing- and framing-sensitive; dropped bytes can desynchronize until the timeout or next header. Middle-button handling for 3-button Microsoft mice is heuristic and toggles state on a specific zero-motion pattern. The packet count can grow beyond base packet lengths for extension protocols, so capability bits and protocol type must match the actual device. Unknown MZ++ packet subtypes are warning-logged but ignored.

## Test/Build Signals

Build requires serio RS-232 protocol support. Runtime validation should cover all listed serio protocol IDs, packet resynchronization after idle gaps, base motion signs, middle/side/extra buttons, vertical and horizontal wheel events, connect failure unwinding, and disconnect cleanup.
