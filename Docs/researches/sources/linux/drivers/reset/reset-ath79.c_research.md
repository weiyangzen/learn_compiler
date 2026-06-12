# Research: sources/linux/drivers/reset/reset-ath79.c

## Purpose
This file implements the AR71xx/ATH79 reset controller, including a restart handler that triggers a full-chip reset.

## Important APIs/data structures
`struct ath79_reset` holds the MMIO base and `reset_controller_dev`. `FULL_CHIP_RESET` names bit 24. `ath79_reset_ops` implements assert, deassert, and status.

## Control flow
Probe maps the reset register block, registers 32 reset lines, and installs a restart handler. Assert and deassert update bits in the memory-mapped reset register; status reads the same register. Restart asserts the full-chip reset bit and returns `NOTIFY_DONE`.

## Dependencies
The driver depends on platform bus, OF matching, MMIO, restart-handler support, and reset-controller APIs.

## Integration points
The OF compatible is `qca,ar7100-reset`. Kconfig defaults to `ATH79` and can be built for compile testing.

## Risks
The restart handler directly writes the full-chip reset bit, so incorrect registration priority or compatible placement could affect reboot behavior. All 32 bits are exposed as reset lines.

## Test/build signals
Built by `CONFIG_RESET_ATH79`. Runtime signs include reset-controller registration and successful `devm_register_restart_handler()`; failure to register restart logs only a warning.
