# Research: sources/linux/drivers/media/cec/core/cec-pin-error-inj.c

## Purpose
This file implements debugfs-configurable error injection for software-pin CEC adapters. It lets testers perturb transmit and receive timing, acknowledgements, bytes, arbitration, low-drive behavior, and custom/glitch pulses.

## Important APIs/Data Structures
`struct cec_error_inj_cmd` maps command names to bit offsets and argument indexes. Exported-to-core functions include `cec_pin_rx_error_inj`, `cec_pin_tx_error_inj`, `cec_pin_error_inj_parse_line`, and `cec_pin_error_inj_show`. State is stored in `struct cec_pin` arrays `error_inj` and `error_inj_args`, plus flags such as `rx_no_low_drive`, `tx_ignore_nack_until_eom`, `tx_custom_pulse`, and glitch timing fields.

## Control Flow
The debugfs write path in `cec-core.c` passes lines to `cec_pin_error_inj_parse_line()`. The parser handles global clears, RX/TX clears, boolean settings, timing settings, and per-opcode or `any` error-injection commands with modes `off`, `once`, `always`, or `toggle`. Runtime pin code calls `cec_pin_rx_error_inj()` and `cec_pin_tx_error_inj()` to choose opcode-specific or global settings. `cec_pin_error_inj_show()` prints help text and current active settings.

## Dependencies
The file depends on `CONFIG_CEC_PIN_ERROR_INJ`, debugfs via the core, seq_file output, CEC pin internals from `cec-pin-priv.h`, and parsing helpers such as `kstrtou8`/`kstrtou32`.

## Integration Points
`cec-pin.c` uses the parsed flags while running its transmit and receive state machines. `cec-core.c` exposes the parser and show callbacks as `debugfs/cec/cecN/error-inj` when the adapter ops include them.

## Risks
Parser validation is safety-critical for array indexes and bit positions. The code intentionally accepts destructive bus behavior, so it must remain debugfs-only. A notable local risk is that the `tx-custom-high-usecs` parser assigns `tx_glitch_high_usecs` rather than `tx_custom_high_usecs`, which would make that command affect glitch timing instead of custom high pulse timing.

## Test/Build Signals
Signals include successful builds with `CEC_PIN`, `CEC_PIN_ERROR_INJ`, and `DEBUG_FS`; readable error-injection help in debugfs; parser acceptance/rejection of valid and invalid commands; and observable injected NACK, arbitration-lost, byte-add/remove, low-drive, and custom timing behavior on a software-pin CEC adapter.
