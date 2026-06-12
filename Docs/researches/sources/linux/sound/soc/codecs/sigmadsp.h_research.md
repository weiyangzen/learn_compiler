# Research: sources/linux/sound/soc/codecs/sigmadsp.h

## Purpose
`sigmadsp.h` declares the public interface and shared state for the SigmaDSP firmware helper subsystem. It is used by the generic core and by transport wrappers or codec drivers that embed SigmaDSP firmware loading.

## Important APIs/Data Structures
`struct sigmadsp_ops` currently exposes optional `safeload`. `struct sigmadsp` stores ops, firmware control/data lists, PCM rate constraints, current samplerate, attached ASoC component, parent device, mutex, transport context, and transport read/write callbacks. Public prototypes cover generic initialization, regmap and I2C initialization, component attachment, samplerate setup, reset notification, and PCM parameter restriction.

## Control Flow
The header contains no executable control flow. Its declarations define the lifecycle used by implementation files: initialize with a firmware name, set transport callbacks through a wrapper, attach to an ASoC component, restrict PCM rates during startup, call setup for a selected samplerate, and reset when hardware state is lost.

## Dependencies
The header depends on Linux device/regmap/list declarations and ALSA PCM types. It forward-declares `struct i2c_client`, `struct snd_soc_component`, and `struct snd_pcm_substream` to keep users from needing all implementation headers.

## Integration Points
`sigmadsp.c`, `sigmadsp-i2c.c`, and `sigmadsp-regmap.c` include this header. External codec drivers include it to call the exported APIs and to provide optional `sigmadsp_ops`.

## Risks
The public `struct sigmadsp` exposes internal fields, so users could couple to implementation details instead of treating the exported functions as the contract. Transport callbacks must be filled before setup/control use. The helper assumes byte-addressed firmware payloads and a transport capable of raw byte transfers.

## Test/Build Signals
Build validation is successful compilation of all SigmaDSP core and wrapper files and any codec users. Runtime validation is indirect through firmware load, component attachment, samplerate setup, reset, and PCM constraint behavior.

