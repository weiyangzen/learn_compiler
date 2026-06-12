# Research: sources/linux/drivers/edac/octeon_edac-l2c.c

## Purpose
- Supplies EDAC monitoring for Cavium Octeon secondary cache (L2C) ECC errors.
- Supports two hardware families with different CSR layouts: Octeon1+ and Octeon II/CN68xx-style TAD-based error banks.

## Important APIs/Data Structures
- `octeon_l2c_poll_oct1()`: polls `CVMX_L2T_ERR` and `CVMX_L2D_ERR` for Octeon1+ tag/data errors.
- `_octeon_l2c_poll_oct2()` and `octeon_l2c_poll_oct2()`: poll Octeon II per-TAD tag/data/VBF error CSRs and emit formatted EDAC events.
- `edac_device_ctl_info`: allocated with one or four instances depending on model, with block `0` for tags and block `1` for data.

## Control Flow
- `octeon_l2c_probe()` decides the number of TAD instances (`4` on CN68xx, otherwise `1`) and allocates an EDAC device object.
- For Octeon1+:
  - Probe disables hardware interrupt enable bits in `CVMX_L2T_ERR` and `CVMX_L2D_ERR` because the driver operates in poll mode.
  - `edac_check` is set to `octeon_l2c_poll_oct1()`.
- For later hardware:
  - `edac_check` is set to `octeon_l2c_poll_oct2()`, which loops over all instances and calls the per-TAD helper.
- Poll handlers read sticky error CSRs, classify single-bit faults as CE and double-bit faults as UE, format brief context strings, and write back reset masks to clear the latched conditions.
- `octeon_l2c_remove()` simply unregisters and frees the EDAC device.

## Dependencies
- Depends on Octeon CSR access via `<asm/octeon/cvmx.h>`.
- Uses EDAC device-core helpers from the generic EDAC subsystem.
- `OCTEON_IS_MODEL()` and `OCTEON_IS_OCTEON1PLUS()` select the hardware-specific path at runtime.

## Integration Points
- Exposes a platform driver named `"octeon_l2c_edac"`.
- Integrates only with the EDAC device layer, not the memory-controller or PCI layers.
- The number of EDAC instances is tied directly to cache TAD topology.

## Risks
- The probe path writes `l2d_err.u64` back through `CVMX_L2T_ERR` in the Octeon1+ branch, which looks suspicious and is worth manual scrutiny on real hardware.
- This driver is polling-only and does not preserve deeper fault metadata beyond the short formatted messages.
- Error decoding is model-specific and depends on Octeon CSR unions matching the actual silicon revision.

## Test/Build Signals
- Successful registration requires `edac_device_add_device()` and Octeon platform support.
- There is no built-in injection path here; validation relies on synthetic CSR fault generation elsewhere or real hardware events.
- Runtime logs and EDAC CE/UE counters are the primary operational signals.
