# Research: sources/linux/sound/soc/intel/avs/tgl.c

## Purpose
`tgl.c` implements Tiger Lake-specific AVS DSP operation wiring. It constrains core power/reset/stall operations to the main core, configures base firmware with crystal clock and PCI hardware identity, and publishes `avs_tgl_dsp_ops`.

## Important APIs/data structures
- `avs_tgl_dsp_core_power()`, `avs_tgl_dsp_core_reset()`, and `avs_tgl_dsp_core_stall()` mask operations to `AVS_MAIN_CORE_MASK` and delegate to common DSP helpers.
- `avs_tgl_set_xtal_freq()` reads CPUID leaf `0x15` ECX and sends `AVS_FW_CFG_XTAL_FREQ_HZ` when available.
- `avs_tgl_config_basefw()` sends `AVS_FW_CFG_BUS_HARDWARE_ID` using `struct avs_bus_hwid`.
- `avs_tgl_dsp_ops` selects CNL interrupt handling, HDA load/transfer paths, ICL log/PM paths, and APL coredump/log-status helpers.

## Control flow
- Core operations return success when the requested mask does not include the main core; otherwise they call generic core power/reset/stall functions.
- Base firmware configuration first attempts to set crystal frequency, then builds bus hardware ID from PCI device/subsystem/revision fields and sends it through `avs_ipc_set_fw_config()`.
- IPC firmware return codes are translated with `AVS_IPC_RET()` where appropriate.

## Dependencies
- Includes PCI and CPUID APIs plus `avs.h`, `debug.h`, and `messages.h`.
- Depends on common DSP helper functions and ICL/APL/CNL helper symbols defined elsewhere in the AVS driver.
- Uses `struct pci_dev` from `adev->base.pci`.

## Integration points
- Platform matching selects `avs_tgl_dsp_ops` for TGL-generation devices.
- Base-firmware config integrates with the firmware IPC setup phase after firmware is alive.
- The hardware ID sent here lets firmware tailor behavior to the PCI device/subsystem.

## Risks
- CPUID frequency is optional; firmware must operate correctly when no XTAL config is sent.
- Only main-core operations are forwarded; requests for additional cores are ignored.
- The subsystem field packs vendor and device into one `u32`; firmware and driver must agree on endian/field layout.

## Test/build signals
- Build catches availability of CPUID and shared AVS helper symbols.
- Runtime boot logs should show no base-firmware config errors and successful firmware/hardware config retrieval afterward.
- Hardware tests should include platforms with and without CPUID leaf `0x15` frequency data.
