# Research: sources/linux/drivers/net/wireless/ath/ath10k/hif.h

## Purpose

This header defines the ath10k Host Interface (HIF) abstraction. HIF isolates the common driver from bus-specific implementations such as PCI, SDIO, USB, or other transport layers. It provides a function table and inline wrappers for firmware download, BMI messaging, diagnostic memory access, data transfer, pipe mapping, power management, and bus-specific logging or calibration services.

## Important APIs/data structures

- `enum ath_dbg_mode` names firmware log transport modes: diagnostic access or copy-engine based logging.
- `struct ath10k_hif_sg_item` describes one scatter-gather transfer item with transfer ID, optional completion context, virtual address, DMA address, and length.
- `struct ath10k_hif_ops` is the transport vtable. Required-style operations include `tx_sg`, `diag_read`, `exchange_bmi_msg`, `start`, `stop`, `map_service_to_pipe`, `get_default_pipe`, `get_free_queue_number`, `power_up`, and `power_down`. Optional operations are guarded in wrappers, including `diag_write`, `start_post`, `get_htt_tx_complete`, `send_complete_check`, suspend/resume, register access, calibration EEPROM fetch, target info, and target log mode.
- Inline wrappers such as `ath10k_hif_tx_sg()`, `ath10k_hif_power_up()`, and `ath10k_hif_map_service_to_pipe()` centralize access to `ar->hif.ops`.

## Control flow

Callers invoke small inline wrappers rather than dereferencing `ar->hif.ops` directly. The wrappers either forward immediately to the bus operation or return a conservative default for optional support: `-EOPNOTSUPP` for unsupported operations, `0` for optional post-start/HTT-complete hooks, and a warning plus sentinel value for unsupported `read32`.

The expected lifecycle encoded by the API is: power up into BMI mode, exchange BMI/download messages, start regular HIF operation, optionally run post-start hooks, send HTC/HTT traffic through mapped pipes, stop regular operation, and power down. Suspend/resume and diagnostic/register access are side channels used by power management, debug, and firmware control paths.

## Dependencies

The header depends on `core.h` for `struct ath10k` and firmware mode definitions, `bmi.h` for `struct bmi_target_info`, and `debug.h` for warning output. It also uses Linux kernel types such as `dma_addr_t`, fixed-width integers, and errno values.

## Integration points

HTC uses `ath10k_hif_tx_sg()`, `ath10k_hif_map_service_to_pipe()`, and `ath10k_hif_send_complete_check()` for endpoint transport and control-response polling. HTT uses `ath10k_hif_get_htt_tx_complete()` to adjust completion and credit-flow behavior. Firmware boot and calibration code use BMI exchange, power, target info, calibration EEPROM, diagnostic, and log-mode hooks. Bus drivers populate `ar->hif.ops`.

## Risks

Because many wrappers assume non-NULL required callbacks, a partially initialized `ar->hif.ops` can crash early and clearly. Optional operations must be checked consistently through wrappers to avoid NULL dereferences. The `read32` unsupported fallback returns `0xdeaddead`, which is diagnostic rather than a valid hardware read. DMA addresses in `ath10k_hif_sg_item` must match the bus implementation's mapping expectations.

## Test/build signals

Build signals include successful compilation of all bus backends against `struct ath10k_hif_ops` and all common call sites through the wrappers. Runtime signals include successful firmware BMI exchange, service-to-pipe mapping during HTC service connection, HTT traffic submission through `tx_sg`, suspend/resume behavior on supported buses, and expected `-EOPNOTSUPP` behavior for unsupported optional features.
