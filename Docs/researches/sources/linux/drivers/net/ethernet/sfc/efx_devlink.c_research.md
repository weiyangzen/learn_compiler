# Research: sources/linux/drivers/net/ethernet/sfc/efx_devlink.c

## Purpose
Implements SFC devlink registration, devlink info reporting, firmware flash update dispatch, and EF100 devlink port registration/address operations for PFs and VF representors.

## Important APIs/Data Structures
- `struct efx_devlink` stores the owning `struct efx_nic`.
- `sfc_devlink_ops` provides `.info_get` and `.flash_update`.
- `sfc_devlink_port_ops` provides port function hardware address get/set when SR-IOV is enabled.
- `efx_probe_devlink_and_lock()`, `efx_probe_devlink_unlock()`, `efx_fini_devlink_lock()`, and `efx_fini_devlink_and_unlock()` manage devlink lifetime.
- EF100 port helpers set/unset PF and representor devlink ports.

## Control Flow
Probe skips VFs, allocates devlink private storage, locks devlink, stores `efx`, and registers the instance. Info reporting queries board config, stored NVRAM partition versions, and running firmware versions across multiple `MC_CMD_GET_VERSION` response lengths. Flash update forwards firmware data to `efx_reflash_flash_firmware()`. With SR-IOV, devlink port registration looks up MAE mports, sets PCI PF/VF attributes, registers ports, and address operations translate devlink requests into client-ID lookup and MCDI MAC get/set commands.

## Dependencies
- Devlink API from `<net/devlink.h>` via the header and kernel runtime.
- EF100 NIC, MAE, representor, MCDI, MCDI function helpers, RTC formatting, and reflash support.
- Conditional SR-IOV sections depend on `CONFIG_SFC_SRIOV`.

## Integration Points
- Called during PCI probe/remove and EF100 representor lifecycle.
- Devlink info surfaces firmware, board, FPGA, datapath, SoC, expansion ROM, and UEFI version strings.
- Devlink flash integrates with `efx_reflash.c` for NVRAM update execution.
- Devlink port MAC set is limited to VF mports and uses EF100 client MAC MCDI commands.

## Risks
- Running version parsing depends on MCDI output length and flags; reading a field without checking availability would corrupt reported info.
- `efx_devlink_info_get()` ORs errors but returns zero after setting extack, so consumers see partial info with diagnostic text rather than hard failure.
- Devlink port address set must reject PF/non-local ports to prevent unauthorized MAC changes.
- Devlink lifetime is lock-sensitive; registration/unregistration must pair with devl lock/unlock correctly.

## Test/Build Signals
- Build coverage should include both SR-IOV and non-SR-IOV configs.
- Runtime validation includes `devlink dev info`, `devlink dev flash`, PF/VF devlink port listing, VF port MAC get/set, and PCI remove cleanup.
