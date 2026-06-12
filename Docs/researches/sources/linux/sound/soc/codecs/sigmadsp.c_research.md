# Research: sources/linux/sound/soc/codecs/sigmadsp.c

## Purpose
`sigmadsp.c` is the generic Analog Devices SigmaStudio firmware helper for ASoC codecs. It loads SigmaDSP firmware files, validates headers and CRCs, parses data/control/samplerate sections, creates ALSA byte controls, writes samplerate-specific program/data blocks, and preserves cached control values across setup changes.

## Important APIs/Data Structures
Internal structures include `sigmadsp_control` for ALSA controls and cached bytes, `sigmadsp_data` for firmware data blocks, v2 chunk structs, v1 action structs, and the firmware header. Public exported APIs are `devm_sigmadsp_init()`, `sigmadsp_attach()`, `sigmadsp_setup()`, `sigmadsp_reset()`, and `sigmadsp_restrict_params()`. Transport is abstracted through `sigmadsp->write` and `sigmadsp->read`; optional `sigmadsp_ops->safeload` is used for small atomic control writes.

## Control Flow
Initialization allocates a devres-backed `struct sigmadsp`, initializes lists/lock, requests firmware, verifies size, magic `ADISIGM`, CRC, and version, then dispatches to v1 action parsing or v2 chunk parsing. Data chunks populate `data_list`, control chunks populate `ctrl_list`, and samplerate chunks populate PCM rate constraints. `sigmadsp_attach()` creates ALSA byte controls for each firmware control, marking controls inactive if their samplerate mask does not match. `sigmadsp_setup()` maps a requested rate to a samplerate mask, writes matching data blocks, activates/deactivates controls, restores cached control values, and records the current samplerate. `sigmadsp_reset()` deactivates controls and clears current samplerate.

## Dependencies
The file depends on Linux firmware loading, CRC32, list management, mutexes, dynamic allocation, and ASoC/ALSA control APIs. It requires transport callbacks supplied by wrappers such as `sigmadsp-i2c.c` or `sigmadsp-regmap.c`.

## Integration Points
Codec drivers initialize a SigmaDSP instance with a firmware name, attach it in component probe, call `sigmadsp_restrict_params()` during PCM startup if needed, and call `sigmadsp_setup()` once the sample rate is known. ALSA mixer controls are added directly to the component card. Firmware files define which memory blocks and controls exist.

## Risks
Firmware parsing is security-sensitive: length, alignment, CRC, control-name validation, and upper size limit protect against malformed blobs. `release_firmware(fw)` is called even if `request_firmware()` failed, which depends on `fw` being safe in that path and is a notable lifecycle risk. Control private data remains owned by the SigmaDSP instance, so the documented attach lifetime must be respected until card disconnect. Samplerate masks rely on at most 32 rates and correct firmware metadata. ReadBack controls intentionally bypass caching.

## Test/Build Signals
Build validation includes exported symbols, firmware API, ALSA control creation, and transport-neutral compilation. Runtime tests should cover invalid firmware size/magic/CRC/version, v1 and v2 parsing, samplerate constraints, control activation changes, cached control restoration, safeload versus normal writes, readback controls, and reset/setup transitions.

