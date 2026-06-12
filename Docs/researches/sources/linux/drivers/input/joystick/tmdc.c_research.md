# Research: sources/linux/drivers/input/joystick/tmdc.c

## Purpose
This file implements the ThrustMaster DirectConnect gameport joystick family driver. It supports up to two devices on one gameport, reads packet data with raw gameport timing, identifies known models, and reports model-specific axes, hats, and buttons.

## Important APIs and Data Structures
- `struct tmdc` stores the shared gameport, up to two `struct tmdc_port` instances, read/error counters, and an `exists` bitmask.
- `struct tmdc_port` stores one logical input device, model mode, axis/button maps, and physical/name strings.
- `tmdc_models` describes known models, including Millennium 3D Inceptor, Rage 3D Gamepad, Attack Throttle, FragMaster, and Fusion GamePad.
- `tmdc_read_packet()` decodes two simultaneous serial-like packet streams from gameport upper bits.
- `tmdc_parse_packet()` validates the mode byte and reports axes, hat axes, buttons, and synchronization.
- `tmdc_setup_port()` configures one input device from the detected model or generic descriptor byte.

## Control Flow
During connect, the driver allocates `struct tmdc`, opens the gameport in raw mode, reads one packet to determine which ports exist, installs a poll handler, and sets up an input device for each present port. During polling, `tmdc_poll()` reads both channels, checks the returned bitmask against `exists`, parses each present packet, and increments bad-read counters on mismatches. Opening any input device starts gameport polling; closing stops it.

## Dependencies
The driver depends on gameport raw access, input core, kernel delay/timing, jiffies, module infrastructure, and allocation APIs. It uses ThrustMaster gameport vendor IDs and gameport poll callbacks.

## Integration Points
It registers via `module_gameport_driver(tmdc_drv)`. Known models map to Linux input axes and buttons using static descriptor tables. Unknown models derive axis and button counts from `TMDC_BYTE_DEF`, preserving basic input support.

## Risks
`tmdc_read_packet()` relies on precise strobe/start timing with local IRQs disabled, making it sensitive to CPU speed and interrupt latency. Unknown-device fallback can expose generic capabilities that do not match real hardware. Hat conversion for Attack Throttle indexes `tmdc_hat_to_axis[(data[i] - 141) / 25]` and assumes valid hardware values. The physical path formatting uses the loop variable after setup loops, so path numbering deserves review if this code is modified.

## Test and Build Signals
Build requires gameport and input support. Runtime validation should cover one-port and two-port devices, known and unknown model IDs, polling start/stop, packet mode mismatch handling, and correct events through `evtest`. Kernel logs and the `reads`/`bads` counters are useful for timing regressions.
