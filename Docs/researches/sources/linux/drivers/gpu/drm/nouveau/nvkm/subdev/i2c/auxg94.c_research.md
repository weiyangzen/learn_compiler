# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxg94.c

## Purpose
Implements the G94-era AUX hardware access path, including register init/fini and transfer behavior for AUX channels on that generation.

## Important APIs/Data Structures
Defines `struct g94_i2c_aux`, helper init/fini routines, a G94 AUX function table, `g94_i2c_aux_xfer`, `g94_i2c_aux_new_`, and `g94_i2c_aux_new`.

## Control Flow
Construction records the AUX channel address/index. Init programs the hardware state, transfer code submits AUX requests to the G94 registers, waits for completion/status, and fini restores or disables channel state.

## Dependencies
Depends on `auxch.h`, pad infrastructure, and MMIO access through the underlying Nouveau device/subdev helpers.

## Integration Points
Used by G94/GK104-style pad factories when BIOS DCB entries describe NVIO AUX channels.

## Risks
Timeouts, reply-code decoding, and hardware status clearing are generation-specific. Incorrect masking can leave AUX IRQ/status bits pending or make DP probing flaky.

## Test/Build Signals
Runtime validation is successful AUX transfer on G94-family devices, correct hotplug completion status, and absence of AUX timeout errors during DP probing.
