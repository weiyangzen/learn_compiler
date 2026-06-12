# Research: sources/linux/drivers/ata/sata_gemini.h

## Purpose
This header declares the public interface for the Gemini SATA bridge helper implemented in `sata_gemini.c`. It allows other drivers to obtain bridge state, query muxing, test whether a given ATA controller is bridged to SATA, and start or stop individual bridge instances.

## Important APIs/data structures
- Forward declaration `struct sata_gemini`.
- `enum gemini_muxmode`: the four supported ATA/SATA mux arrangements, `GEMINI_MUXMODE_0` through `GEMINI_MUXMODE_3`.
- Exported function prototypes:
  - `gemini_sata_bridge_get()`
  - `gemini_sata_bridge_enabled()`
  - `gemini_sata_get_muxmode()`
  - `gemini_sata_start_bridge()`
  - `gemini_sata_stop_bridge()`

## Control flow
This header contains declarations only. At runtime, a consumer would typically obtain the singleton via `gemini_sata_bridge_get()`, inspect `gemini_sata_bridge_enabled()` and `gemini_sata_get_muxmode()`, then bracket controller use with `gemini_sata_start_bridge()` and `gemini_sata_stop_bridge()`.

## Dependencies
- Depends on the implementation in `sata_gemini.c`.
- Uses plain C declarations only; no Linux-specific includes are required here beyond whatever the consumer already includes for `bool`.

## Integration points
- Serves as the contract between the Gemini bridge platform driver and ATA host drivers that need to cooperate with it.
- The enum values encode routing choices that affect how IDE controllers map to SATA bridges and external IDE pins.

## Risks
- The header exposes only a partial opaque API, so consumers must rely on implementation guarantees such as singleton lifetime and probe ordering.
- Incorrect interpretation of `gemini_muxmode` by consumers would produce routing mismatches.

## Test/build signals
- Minimal header-only artifact; successful build depends on prototype consistency with `sata_gemini.c`.
- The presence of explicit start/stop APIs signals that clock and bridge enable sequencing are expected at runtime.
