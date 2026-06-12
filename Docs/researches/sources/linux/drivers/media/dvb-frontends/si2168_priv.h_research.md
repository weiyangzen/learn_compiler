# Research: sources/linux/drivers/media/dvb-frontends/si2168_priv.h

## Purpose

`si2168_priv.h` defines private firmware names, chip IDs, state, and command-buffer structures for the Si2168 demodulator implementation.

## Important APIs/Data Structures

- Firmware constants name A20, A30, B40, and D60 firmware blobs.
- `struct si2168_dev` stores I2C command mutex, tuner mux, frontend, cached delivery system/status, chip ID/version, firmware name, TS mode, and state flags for active/warm/initialized/clock/inversion behavior.
- Chip ID macros encode supported Si2168 revisions.
- `SI2168_ARGLEN` and `struct si2168_cmd` define the maximum firmware command buffer and read/write lengths.

## Control Flow

The header itself has no runtime control flow. `si2168.c` uses the state flags to gate tuning/status, choose firmware, manage sleep/resume warm state, serialize command I2C traffic, and drive the tuner I2C mux.

## Dependencies

It includes the public `si2168.h`, DVB frontend APIs, firmware APIs, I2C mux support, and kernel utilities.

## Integration Points

Only the Si2168 implementation consumes this header. Firmware names integrate with `request_firmware()` and `MODULE_FIRMWARE`; chip IDs integrate probe-time revision selection with the correct blob.

## Risks

Unsupported chip IDs fail probe even if the hardware is otherwise similar. `SI2168_ARGLEN` bounds firmware command records; firmware with longer records is rejected. State flags must remain coherent across init, sleep, resume, and remove to avoid tuning an inactive chip or reusing stale firmware state.

## Test/Build Signals

Compilation validates the private types and constants. Runtime validation includes supported chip-ID matching, firmware-name selection, command buffer length handling, mutex-protected command execution, tuner mux lifecycle, and active/warm/initialized transitions across suspend/resume.
