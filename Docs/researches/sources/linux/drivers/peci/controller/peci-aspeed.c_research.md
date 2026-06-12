# Research: sources/linux/drivers/peci/controller/peci-aspeed.c

## Purpose
Implements the ASPEED AST2400/AST2500/AST2600 PECI controller driver, registering a PECI bus controller backed by ASPEED MMIO registers, IRQ completion, reset control, and a programmable PECI clock divider.

## Important APIs/data structures
`struct aspeed_peci` stores controller, device, MMIO base, reset, IRQ, lock, completion, clock, requested clock frequency, status, and command timeout. `struct clk_aspeed_peci` implements a clock provider wrapper. The key controller op is `aspeed_peci_xfer()`.

## Control flow
Probe maps registers, gets IRQ, requests the interrupt handler, initializes completion/spinlock, deasserts reset with managed cleanup, reads and sanitizes `clock-frequency` and `cmd-timeout-ms`, initializes registers, registers a divider clock from the parent clock, sets/enables it, enables the PECI controller, and calls `devm_peci_controller_add()`. Transfer checks buffer lengths and idle state, resets hardware if stuck, writes command header and TX dwords, fires the command, waits for IRQ completion, validates `CMD_DONE`, then reads RX dwords. The IRQ handler records interrupt status, clears hardware status, completes transfers, and clears command state.

## Dependencies
Depends on platform devices, OF matching, MMIO, reset and clock frameworks, completions, spinlocks, `linux/peci.h`, unaligned access helpers, bitfield macros, and managed device APIs.

## Integration points
Matches DT compatibles `aspeed,ast2400-peci`, `aspeed,ast2500-peci`, and `aspeed,ast2600-peci`. Registers with the PECI core through `devm_peci_controller_add()` and imports the PECI namespace.

## Risks
TX/RX loops use dword register accesses and rely on maximum buffer size being a multiple of four. Idle recovery resets and reinitializes the controller, so reset/clock resources must be valid. Non-`CMD_DONE` interrupt status returns `-EIO`.

## Test/build signals
Build is gated by `CONFIG_PECI_ASPEED`. Runtime signals include successful DT probe, reset deassertion, clock registration/rate setting, IRQ completion, and successful PECI transactions without timeout or bad-status debug logs.
