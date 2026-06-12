# Research: sources/linux/drivers/net/ethernet/sfc/siena/siena_sriov.h

## Purpose
`siena_sriov.h` defines Siena SR-IOV geometry constants and declares the PF-side SR-IOV operations implemented in `siena_sriov.c`.

## Important APIs/data structures
- `EFX_VI_SCALE_MAX`, `EFX_VI_BASE`, and `EFX_VF_COUNT_MAX` describe Siena VF virtual-interface mapping limits.
- `EFX_MAX_VF_EVQ_SIZE` and `EFX_VF_BUFTBL_PER_VI` size per-VF buffer-table reservations.
- Lifecycle APIs: `efx_siena_sriov_configure()`, `efx_siena_sriov_init()`, `efx_siena_sriov_fini()`, `efx_siena_sriov_wanted()`, and `efx_siena_sriov_probe()`.
- Event/reset APIs: `efx_siena_sriov_reset()`, `efx_siena_sriov_flr()`, `efx_siena_sriov_event()`, `efx_siena_sriov_tx_flush_done()`, `efx_siena_sriov_rx_flush_done()`, and `efx_siena_sriov_desc_fetch_err()`.
- Netlink VF config APIs: MAC, VLAN, spoof-check, and VF config getters.

## Control flow
This header has no runtime control flow. Under `CONFIG_SFC_SIENA_SRIOV`, `efx_siena_sriov_enabled()` reports `efx->vf_init_count != 0` and workqueue init/fini prototypes are visible. Without that config, the enabled helper is a constant false.

## Dependencies
It includes `net_driver.h` for `struct efx_nic`, `efx_qword_t`, DMA queue sizing, and VF counters. The buffer-table formula depends on `EFX_MAX_DMAQ_SIZE`, `EFX_BUF_SIZE`, and `sizeof(efx_qword_t)`.

## Integration points
`siena.c` includes this header to wire SR-IOV callbacks into the NIC type. Event processing and flush completion paths call the declared event helpers. PF netdev SR-IOV ioctl/netlink handlers reach these functions through generic wrappers.

## Risks
The VI mapping constants are firmware and hardware ABI assumptions; changing them can invalidate VF BAR decoding and buffer-table allocation. The config-guarded inline has different behavior depending on kernel configuration, so callers must not assume SR-IOV state exists when the feature is disabled.

## Test/build signals
Build signals are config-dependent: with `CONFIG_SFC_SIENA_SRIOV`, all declarations must match `siena_sriov.c`; without it, callers should compile with `efx_siena_sriov_enabled()` returning false. Runtime validation is visible in SR-IOV probe/init logs and VF event handling.
