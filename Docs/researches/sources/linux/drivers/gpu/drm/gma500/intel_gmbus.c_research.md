# Research: sources/linux/drivers/gpu/drm/gma500/intel_gmbus.c

## Purpose
Implements the Intel GMBUS I2C adapters used by the GMA500 DRM driver for DDC and display-side control traffic. It also provides a GPIO bit-banging fallback for pins where hardware GMBUS is disabled, unreliable, or explicitly forced.

## Important APIs/Data Structures
Public entry points are `gma_intel_i2c_reset()`, `gma_intel_setup_gmbus()`, `gma_intel_gmbus_set_speed()`, `gma_intel_gmbus_force_bit()`, and `gma_intel_teardown_gmbus()`. `struct intel_gmbus` stores the registered `i2c_adapter`, fallback adapter, and GMBUS0 programming value. The private `struct intel_gpio` wraps an `i2c_algo_bit_data` adapter over GPIO registers.

## Control Flow
Setup allocates `GMBUS_NUM_PORTS` adapters, chooses `aux_reg` on MRST and `vdc_reg` otherwise, registers each adapter, initializes conservative 100 kHz speed, and currently creates bit-bang fallback adapters by default. Transfers either route directly to `intel_i2c_quirk_xfer()` when `force_bit` exists or program GMBUS0/1/2/3 for read and write cycles, then clear errors or fall back after timeout.

## Dependencies
Depends on Linux I2C core, `i2c-algo-bit`, MMIO helpers, `psb_drv.h`, `psb_intel_drv.h`, and `psb_intel_reg.h` register definitions.

## Integration Points
Called from PSB and Oaktrail chip setup/teardown. The resulting adapters are consumed by LVDS, SDVO, HDMI, and EDID probing paths through `dev_priv->gmbus`.

## Risks
`gmbus_func()` calls fallback functionality without using its return value. Timeout fallback creates adapters dynamically and can leave hardware behavior dependent on which pin failed first. Error returns are partial-message counts rather than always negative errors, matching I2C semantics but easy to misuse.

## Test/Build Signals
Build coverage requires GMA500 with I2C enabled. Runtime signals are successful adapter registration, EDID reads, absence of GMBUS timeout logs, and clean teardown without leaked I2C adapters.
