# Research: sources/linux/drivers/net/wireless/ath/ath10k/bmi.c

## Purpose
This file implements ath10k BMI bootloader commands over the active HIF transport, providing target information, memory/register access, code execution, compressed firmware download, start-address programming, and BMI completion.

## Important APIs/Data Structures
- `ath10k_bmi_start()` clears the `done_sent` guard for a boot session.
- `ath10k_bmi_done()` sends `BMI_DONE` once and marks BMI closed.
- `ath10k_bmi_get_target_info()` and `_sdio()` decode target version/type, with an SDIO sentinel/length flow.
- `ath10k_bmi_read_memory()` and `ath10k_bmi_write_memory()` chunk memory transfers through `BMI_MAX_DATA_SIZE`.
- `ath10k_bmi_read_soc_reg()` and `ath10k_bmi_write_soc_reg()` access target SOC registers.
- `ath10k_bmi_execute()` runs target code and returns its result.
- `ath10k_bmi_lz_stream_start()`, `ath10k_bmi_lz_data()`, `ath10k_bmi_lz_data_large()`, and `ath10k_bmi_fast_download()` implement compressed/fast firmware downloads.
- `ath10k_bmi_set_start()` programs the target application entry address.

## Control Flow
Each public command first checks `ar->bmi.done_sent` and refuses commands after BMI has been closed. Commands populate little-endian `struct bmi_cmd` payloads and call `ath10k_hif_exchange_bmi_msg()` with expected response buffers when needed. Memory operations loop over chunks, updating address, buffer pointer, and remaining length. Fast download starts an LZ stream, sends aligned data with optional large chunks, sends a padded trailer for unaligned tails, then starts a dummy stream at address zero to flush target caches.

## Dependencies
- Local `bmi.h` protocol definitions.
- ath10k HIF exchange API for transport-specific BMI message send/receive.
- ath10k debug and warning logging.
- Hardware parameters, especially `bmi_large_size_download`, influence LZ transfer sizing.

## Integration Points
- Used by ath10k firmware-loading and boot code before normal HTC/WMI operation.
- Transport implementations such as PCI/AHB/SDIO provide the BMI exchange mechanism.
- Exported symbols allow bus or helper modules to invoke BMI memory reads where needed.

## Risks
- BMI closure is one-way per boot session; out-of-order callers receive `-EBUSY`.
- `ath10k_bmi_write_memory()` rounds TX lengths to 4 bytes and then fixes accounting; incorrect buffer assumptions could corrupt downloads.
- LZ data paths warn on unaligned chunks and rely on callers or fast-download trailer handling for alignment.
- Response length validation is present for target info and execute, but memory reads trust returned chunk length from the exchange call.

## Test/Build Signals
- Build with ath10k core and transports that exercise BMI exchange.
- Runtime signals include target info read, firmware or board-data download success, optional SOC register access, successful `BMI_SET_APP_START`, and no commands attempted after `BMI_DONE`.
