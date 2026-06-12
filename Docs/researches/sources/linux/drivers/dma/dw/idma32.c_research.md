# Research: sources/linux/drivers/dma/dw/idma32.c

## Purpose
- Implements the Intel iDMA32-specific backend hooks used by the shared DW DMAC core, including crossbar configuration, FIFO partitioning, and variant-specific control-word behavior.
- Adapts the generic DesignWare DMA logic to Intel-integrated controllers such as Merrifield and Elkhart Lake PSE DMA.

## Important APIs/Data Structures
- Channel setup paths are split between `idma32_initialize_chan_xbar()` for crossbar-equipped systems and `idma32_initialize_chan_generic()` for simpler request-line wiring.
- Backend behavior includes `idma32_suspend_chan()`, `idma32_resume_chan()`, `idma32_prepare_ctllo()`, `idma32_bytes2block()`, `idma32_block2bytes()`, and `idma32_encode_maxburst()`.
- Device-level helpers include `idma32_fifo_partition()`, `idma32_disable()`, `idma32_enable()`, and `idma32_set_device_name()`.
- Public wrappers `idma32_dma_probe()` and `idma32_dma_remove()` connect this backend to the transport layers.

## Control Flow
- Probe allocates a `struct dw_dma`, chooses the generic or crossbar channel initializer based on platform quirks, installs iDMA32-specific hooks, and then hands control to `do_dma_probe()`.
- Crossbar initialization first selects the target channel in the register-access register, programs transfer mode and non-snoop bits, configures crossbar DEVFN direction, then writes peripheral ID fields to channel CFG registers.
- FIFO partitioning is applied during enable/disable to divide the default controller FIFO evenly across channels.
- Suspend/resume extend the generic behavior by optionally toggling the drain bit in addition to the standard suspend bit.

## Dependencies
- Depends on PCI device semantics for crossbar DEVFN lookup, generic DMA Engine types, the shared core, and Intel-specific register macros in `regs.h`.
- Uses quirk flags and platform data from `internal.h` to choose xbar versus generic initialization.

## Integration Points
- Selected by `idma32_chip_pdata` and `xbar_chip_pdata` in `internal.h`, then consumed by PCI and platform front-ends for matching devices.
- The shared core calls these hooks transparently once probe installs them, so all descriptor execution still flows through `core.c`.

## Risks
- Crossbar programming is highly platform-specific; wrong direction or DEVFN programming can misroute traffic rather than failing obviously.
- FIFO partition programming on enable/disable changes device-wide behavior and must stay consistent with channel assumptions.
- iDMA32 block-size semantics differ from the generic DW DMAC path, so residue or block-splitting regressions can appear only on this variant.

## Test/Build Signals
- Build success across both PCI and platform wrappers is the first signal.
- Runtime validation includes successful probe on Merrifield/Elkhart-class IDs, correct slave routing, and stable transfers with drain/suspend behavior.
- Good regressions target xbar-enabled devices, FIFO partition persistence, and maxburst translation for peripheral transfers.
