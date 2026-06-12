# Research: sources/linux/sound/soc/fsl/fsl_spdif.h

## Purpose

This header defines the S/PDIF register map, bit fields, enumerations, buffer sizes, supported rates, and supported formats used by `fsl_spdif.c`.

## Important APIs/Data Structures

- Register offsets cover configuration, CDText, phase configuration, interrupts, RX/TX sample data, RX/TX channel status, user/Q channel data, frequency measurement, TX clocking, and extended 192-bit C-channel register blocks.
- `SCR_*` macros define FIFO reset/off/autosync/threshold controls, raw capture, low power, soft reset, DMA enable, validity bit, TX select, and user source selection.
- `SRPC_*` macros define DPLL lock, RX clock source selection, and gain selection fields.
- `enum spdif_gainsel` defines RX DPLL gain multipliers; `SPDIF_DEFAULT_GAINSEL` selects multiplier 8.
- Interrupt masks define DPLL, FIFO, C-channel, validity, symbol/bit, U/Q, RX lock, TX empty, and RX full events.
- `STC_*` macros define TX/system clock source and divider fields.
- `enum spdif_txrate` indexes supported playback sample rates and per-rate clock divisor tables.
- Constants such as `SPDIF_CSTATUS_BYTE`, `SPDIF_UBITS_SIZE`, and `SPDIF_QSUB_SIZE` define IEC958 control payload sizes.

## Control Flow

The header has no runtime flow. `fsl_spdif.c` uses the register and bit macros in probe, startup, trigger, interrupt handling, clock programming, mixer controls, and runtime PM. The tx-rate enum indexes arrays in `struct fsl_spdif_priv`; the rate/format masks populate the DAI capabilities.

## Dependencies

The header assumes ALSA PCM rate and format bit macros are visible through the including C file. It also uses `BIT()` for selected fields. It is tightly coupled to S/PDIF hardware register semantics and to the ALSA IEC958 control model implemented by the C driver.

## Integration Points

Machine-driver-visible capabilities come from `FSL_SPDIF_RATES_PLAYBACK`, `FSL_SPDIF_RATES_CAPTURE`, `FSL_SPDIF_FORMATS_PLAYBACK`, and `FSL_SPDIF_FORMATS_CAPTURE`. Register macros are consumed by regmap callbacks, DAI ops, IRQ handling, clock programming, and mixer controls in `fsl_spdif.c`.

## Risks

Several fields share offsets and write-one-to-clear behavior, so using status and clear registers interchangeably must remain intentional. TX rate enum order must stay aligned with arrays in `fsl_spdif.c`. Capture supports `S24_LE` by default, while optional raw capture expands this dynamically; mismatches can confuse userspace. C-channel extended register definitions are present for SoCs with 192-bit support but are not universally valid.

## Test/Build Signals

Compile failures would indicate missing ALSA bit macros or kernel bit helpers. Runtime issues caused by this header would show as wrong clock dividers, interrupts not clearing, incorrect IEC958 channel status, unsupported sample rates being accepted, or FIFO/DPLL behavior inconsistent with the configured masks.
