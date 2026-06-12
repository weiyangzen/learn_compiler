# Research: sources/linux/drivers/ata/pata_of_platform.c
## Purpose
This file is a thin Open Firmware wrapper around the generic platform PATA helper. Its job is to translate a device-tree `ata-generic` node into the resource and mode information expected by `__pata_platform_probe()`.

## Important APIs/Data Structures
The main entry point is `pata_of_platform_probe()`, backed by a small `pata_platform_sht` host template and the `pata_of_platform_match` OF table. The probe reads `reg-shift`, `pio-mode`, and `ata-generic,use16bit` properties and converts them into a PIO mask and transfer-width flag.

## Control Flow
Probe resolves command and control resources from the first two OF address cells, optionally resolves an IRQ, validates the requested PIO mode, and then delegates everything to `__pata_platform_probe()`. Removal is fully delegated to `ata_platform_remove_one`, so the file contains no custom teardown logic.

## Dependencies
It depends on the OF address/property helpers, platform-device IRQ lookup, libata, and the shared `ata_platform` helper layer. All actual host activation and I/O mapping logic lives in the lower-level platform helper code rather than here.

## Integration Points
The driver binds to `compatible = "ata-generic"` nodes. Its output contract is the same as `pata_platform`: a single libata PIO port configured from firmware-provided register windows and an optional IRQ.

## Risks
The file assumes the first two device-tree resources are command and control windows in the right order, and it only validates the numeric PIO mode range, not whether the underlying platform wiring can actually sustain that mode. If firmware omits properties, the fallback behavior is intentionally minimal and defaults to PIO0-like assumptions.

## Test/Build Signals
The probe emits an info message when `pio-mode` is omitted and an error on invalid resource/property data. Build and registration are standard `module_platform_driver()` plumbing plus the `MODULE_DEVICE_TABLE(of, ...)` entry for autoloading from device tree.
