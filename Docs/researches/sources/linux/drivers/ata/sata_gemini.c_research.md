# Research: sources/linux/drivers/ata/sata_gemini.c

## Purpose
This file is not a libata host driver itself; it is a platform driver that configures the Cortina Gemini SATA bridge and IDE pin muxing around Faraday FTIDE010 ATA blocks. It exposes a small shared API so the actual ATA controller drivers can query bridge state and start or stop individual SATA bridge clocks.

## Important APIs/data structures
- `struct sata_gemini`: singleton state containing MMIO base, mux mode, flags for IDE pins and bridge enablement, and two SATA PCLK handles.
- Exported API:
  - `gemini_sata_bridge_get()`
  - `gemini_sata_bridge_enabled()`
  - `gemini_sata_get_muxmode()`
  - `gemini_sata_start_bridge()`
  - `gemini_sata_stop_bridge()`
- `gemini_sata_setup_bridge()`: programs bridge control registers, waits for PHY ready, and logs online state.
- `gemini_sata_bridge_init()`: acquires clocks, briefly enables them, reads bridge/PHY IDs, and marks the bridge as present.
- `gemini_setup_ide_pins()`: selects a pinctrl state named `ide`.
- `gemini_sata_probe()`: parses DT properties, maps registers, updates global syscon mux bits, optionally initializes the bridge and IDE pins, and publishes the singleton.

## Control flow
Probe allocates `struct sata_gemini`, maps the bridge MMIO region, and acquires the global syscon regmap. If DT requests SATA bridge enablement, `gemini_sata_bridge_init()` acquires and prepares both PCLKs, reads the hardware IDs, and marks the bridge usable. Probe then parses whether plain IDE pins should be enabled and validates that at least one of bridge mode or IDE output mode is requested. The mux mode is read from device tree and written into `GEMINI_GLOBAL_MISC_CTRL`. If IDE pin routing is requested, `gemini_setup_ide_pins()` selects the special pinctrl state. The singleton is then published for other drivers. Runtime bridge consumers call `gemini_sata_start_bridge()` to enable a specific PCLK, delay briefly, and program bridge control until PHY ready; `gemini_sata_stop_bridge()` disables the corresponding clock.

## Dependencies
- Platform-device, regmap/syscon, clock, pinctrl, and OF subsystems.
- MMIO access via `readl()`/`writel()`.
- Exported symbols for cross-driver cooperation.

## Integration points
- Registered as platform driver `gemini_sata_bridge` with OF match `cortina,gemini-sata-bridge`.
- Publishes a singleton object that other ATA-related Gemini drivers can retrieve with `gemini_sata_bridge_get()`.
- Updates global mux bits in a syscon-owned register rather than owning the ATA host itself.
- DT properties control all major behavior: bridge enablement, IDE pins, and ATA mux mode.

## Risks
- Singleton design assumes exactly one bridge instance and would not scale to multiple devices.
- Consumers must tolerate `-EPROBE_DEFER` from `gemini_sata_bridge_get()`.
- Bridge startup is clock-sensitive and relies on polling PHY-ready with a fixed timeout.
- Incorrect DT mux mode or pinctrl state would leave the hardware routed incorrectly even though probe may succeed.

## Test/build signals
- Platform/OF-only module with no libata registration.
- Exports several symbols, so successful link/build matters for downstream Gemini ATA drivers.
- Runtime logs include SATA bridge ID and PHY ID, useful for basic bring-up validation.
