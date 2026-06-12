# Research: sources/linux/drivers/clk/hisilicon/clk-hi6220-stub.c

## Purpose
Implements a stub clock provider for Hi6220 ACPU frequency control, bridging the common clock framework to firmware-managed dynamic frequency scaling backed by SRAM registers and a mailbox channel.

## Important APIs/Data Structures
`struct hi6220_stub_clk` stores the clock hardware, SRAM `regmap`, and mailbox client/channel. `struct hi6220_mbox_msg` and `union hi6220_mbox_data` define the outbound message format used by `hi6220_acpu_set_freq()`.

## Control Flow
`hi6220_stub_clk_probe()` resolves the SRAM syscon phandle, requests a blocking mailbox channel, registers a single `acpu0` clock, publishes it with `of_clk_add_provider()`, and clears DFS scratch registers. Runtime rate queries go through `hi6220_stub_clk_recalc_rate()`, rate selection through `hi6220_stub_clk_determine_rate()`, and updates through `hi6220_stub_clk_set_rate()`, which writes the requested kHz value then sends a mailbox command.

## Dependencies
Relies on syscon/regmap access, mailbox client APIs, DT lookup for `hisilicon,hi6220-clk-sram`, and Linux clock-provider registration. Only the `HI6220_STUB_ACPU0` clock ID is implemented in the current switch statements.

## Integration Points
Exposes a simple OF clock provider for compatible `hisilicon,hi6220-stub-clk`. Integrates with firmware or a remote power-management block via mailbox rather than directly programming PLL/divider registers.

## Risks
The implementation hardcodes support to one clock ID even though more stub IDs are defined, so extending it requires careful switch coverage. It assumes mailbox delivery succeeds without checking the return value from `mbox_send_message()`, and it does not wait for an explicit completion beyond the mailbox client’s blocking send behavior.

## Test/Build Signals
Built as a platform driver registered by `subsys_initcall`. Boot-time success depends on finding the SRAM regmap and mailbox channel; runtime signals include debug logs for registration and absence of `un-supported clock id` or provider registration failures.
