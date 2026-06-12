# Research: sources/linux/drivers/clk/clk-rpmi.c

## Purpose
This driver exposes clocks controlled through the RISC-V RPMI mailbox protocol. Instead of talking to registers directly, it discovers clock count and attributes over the mailbox transport, registers one `clk_hw` per remote clock, and translates common-clock operations into RPMI service messages.

## Important APIs/Data Structures
`struct rpmi_clk_context` stores the device, mailbox channel, client parameters, and negotiated message-size limit. `struct rpmi_clk` holds per-clock identity, rate model, transition latency, name, and `clk_hw`. The protocol layer is represented by request/response structs for `GET_NUM_CLOCKS`, `GET_ATTRIBUTES`, `GET_SUPPORTED_RATES`, `GET_RATE`, `SET_RATE`, and `SET_CONFIG`, with `union rpmi_clk_rates` carrying either discrete or linear supported-rate information.

## Control Flow
`rpmi_clk_probe()` acquires a mailbox channel, validates RPMI base and service-group versions, reads the maximum message payload size, queries the number of clocks, allocates a onecell provider, and enumerates each clock through `rpmi_clk_enumerate()`. Enumeration fetches attributes, fetches supported-rate data, registers the clock, and sets a min/max rate range. Runtime operations such as `recalc_rate`, `set_rate`, and `prepare/unprepare` each serialize the matching RPMI message and translate protocol status codes into Linux errors.

## Dependencies
The file depends on the mailbox subsystem, RPMI message helpers from `linux/mailbox/riscv-rpmi-message.h`, platform devices, and common clock framework APIs. It also assumes the remote firmware implements RPMI clock service group version 1.0 or later.

## Integration Points
Integration happens through `compatible = "riscv,rpmi-clock"` and a mailbox channel referenced by the platform. Other Linux drivers see a standard OF onecell clock provider, but every operation is ultimately serviced by platform firmware over the mailbox transport.

## Risks
Clock latency and availability are bounded by firmware responsiveness, not by local register access. The discrete-rate path intentionally leaves rate choice to firmware by not rounding locally, which is flexible but means callers may not know the final rate until after `recalc_rate()`. `rpmi_clk_disable()` sends a message but ignores the returned status, so disable failures can be lost.

## Test/Build Signals
Build integration is via `module_platform_driver()` and one OF match entry. Runtime bring-up strongly depends on the mailbox attribute checks succeeding; failures there clearly indicate protocol mismatch. There are no explicit tests, so practical validation is successful enumeration plus correct remote rate/enable behavior on hardware or firmware simulators.
