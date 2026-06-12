# Research: sources/linux/drivers/platform/olpc/olpc-xo175-ec.c

## Purpose
This driver implements the OLPC XO-1.75 embedded-controller SPI target transport. It translates generic OLPC EC commands into the XO-1.75 packet protocol, handles asynchronous SPI completion, reports EC events to power-supply and input subsystems, and registers the generic `olpc-ec` platform device.

## Important APIs/Data Structures
- `struct olpc_xo175_ec` stores SPI transfer state, command GPIO, command state machine, response buffer, power button input device, and debug log buffer.
- `enum ec_chan_t` identifies EC packet channels: command switch, command response, keyboard, touchpad, event, debug, and command error.
- `enum ec_state_t` tracks command progress from idle through switch wait, transmitted, response, or error.
- `olpc_xo175_ec_cmds[]` maps accepted command opcodes to expected response lengths.
- `olpc_xo175_ec_driver` supplies the generic core's `ec_cmd` callback.

## Control Flow
Probe allocates state, gets the `cmd` GPIO, initializes the SPI transfer buffers and command state lock, registers a power-button input device, starts background packet reads, registers the generic EC callback, creates the `olpc-ec` platform device, enables all events, and installs `pm_power_off` if free. A command validates argument length and expected response size, initializes state under the spinlock, raises the command GPIO, then waits up to four seconds. SPI completions decode channel/byte packets. `CHAN_SWITCH` sends the command structure, `CHAN_NONE` marks command sent and completes zero-length commands, `CHAN_CMD_RESP` accumulates response bytes, and `CHAN_CMD_ERROR` completes with remote error. Event packets update `olpc_ac` or `olpc_battery`, synthesize `KEY_POWER`, and trigger wakeup events. Debug packets accumulate printable bytes until newline or buffer full.

## Dependencies
The driver depends on SPI target-mode APIs, GPIO descriptors, completions, input, power supply lookup, reboot hooks, PM wakeup helpers, and the generic OLPC EC core. It uses `linux/olpc-ec.h` command identifiers for the generic command layer.

## Integration Points
It binds to `olpc,xo1.75-ec` or SPI ID `xo1.75-ec`, registers the generic `olpc-ec` platform device, forwards power-supply changes to `olpc_ac` and `olpc_battery`, exposes a power button input device, and may become the platform poweroff provider.

## Risks
The SPI protocol is asynchronous and stateful; missed completions, timeout recovery, or suspend races can desynchronize host and EC. Only one global EC platform device is supported. Unknown commands may be allowed if response length is caller-bounded, which is useful but risky. Poweroff loops forever issuing EC power-off commands.

## Test/Build Signals
Build requires `CONFIG_OLPC_XO175_EC`, `SPI_SLAVE`, `INPUT`, and `POWER_SUPPLY`. Runtime signals include SPI probe success, power button input registration, generic `olpc-ec` probe success, successful `CMD_WRITE_EXT_SCI_MASK`, event notifications, and clean suspend/resume hint commands.
