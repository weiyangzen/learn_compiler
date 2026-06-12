# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_idc.c

## Purpose
`ice_idc.c` implements inter-driver communication between the ICE LAN driver and an RDMA auxiliary driver. It allocates and registers auxiliary devices, exports RDMA resource callbacks, forwards events to the auxiliary driver, and manages PF-side RDMA initialization/deinitialization.

## Important APIs/Data Structures
- `ice_send_event_to_aux()` locks the auxiliary device and invokes the RDMA auxiliary driver's `event_handler`.
- Exported RDMA callbacks: `ice_add_rdma_qset()`, `ice_del_rdma_qset()`, `ice_rdma_request_reset()`, `ice_rdma_update_vsi_filter()`, `ice_alloc_rdma_qvector()`, and `ice_free_rdma_qvector()`.
- Auxiliary-device lifecycle: `ice_plug_aux_dev()`, `ice_unplug_aux_dev()`, and release callback `ice_adev_release()`.
- RDMA setup lifecycle: `ice_init_rdma()`, `ice_rdma_finalize_setup()`, and `ice_deinit_rdma()`.
- `ice_aux_id` is a global `XARRAY_ALLOC1` used to allocate unique auxiliary device IDs.
- `struct iidc_rdma_core_dev_info` and `struct iidc_rdma_priv_dev_info` carry PCI, netdev, VSI, QoS, MMIO, and protocol information to the RDMA driver.

## Control Flow
1. `ice_init_rdma()` checks `ice_is_rdma_ena()`, allocates `cdev_info` and private RDMA info, allocates an auxiliary ID, records PF ID and MMIO address, and advertises RoCEv2 protocol support.
2. After VSI/DCB rebuilds, `ice_rdma_finalize_setup()` fills netdev/vport/QoS details and calls `ice_plug_aux_dev()`.
3. `ice_plug_aux_dev()` creates an `iidc_rdma_core_auxiliary_dev`, sets parent/release/name/id, initializes and adds the Linux auxiliary device, then stores it under `pf->adev_mutex` and sets `ICE_FLAG_AUX_DEV_CREATED`.
4. The RDMA auxiliary driver calls exported callbacks to allocate qsets, filters, resets, and IRQ vectors.
5. Events flow from ICE to RDMA through `ice_send_event_to_aux()`, which requires task context and protects driver lookup with device and PF mutex locking.
6. `ice_unplug_aux_dev()` clears the PF's auxiliary-device pointer, deletes/uninitializes the auxiliary device, and `ice_deinit_rdma()` frees ID/private/core state.

## Dependencies
- Linux auxiliary bus, xarray, MSI-X `msi_map`, and exported GPL symbols.
- Intel IIDC RDMA headers and structures.
- ICE RDMA enablement and QoS/DCB helpers: `ice_is_rdma_ena()`, `ice_setup_dcb_qos_info()`, `ice_cfg_vsi_rdma()`, `ice_ena_vsi_rdma_qset()`, `ice_dis_vsi_rdma_qset()`, and `ice_cfg_rdma_fltr()`.
- ICE reset and interrupt allocation helpers: `ice_schedule_reset()`, `ice_alloc_irq()`, and `ice_free_irq()`.
- Main VSI lookup and PF/VSI state stored in `struct ice_pf`.

## Integration Points
- Provides the LAN driver side of the auxiliary RDMA interface used by a separate RDMA core driver.
- Uses `pf->cdev_info`, `pf->aux_idx`, `pf->adev_mutex`, and `ICE_FLAG_AUX_DEV_CREATED`.
- RDMA qset setup integrates with the scheduler and traffic-class configuration of the main VSI.
- RDMA filter updates mutate `vsi->info.q_opt_flags`.
- Reset requests from RDMA are translated to ICE PF reset or core reset scheduling.

## Risks
- Auxiliary-driver lookup must hold `device_lock()` as documented; bypassing that can race driver bind/unbind.
- `ice_send_event_to_aux()` refuses non-task context, so callers from interrupt context would silently drop events after a warning.
- RDMA qset add/delete depends on VSI existence and RDMA enablement; stale vport IDs or rebuild races return errors.
- IRQ allocation delegates to the shared ICE IRQ tracker; leaks or double frees affect LAN and RDMA vectors.
- `ice_deinit_rdma()` assumes RDMA was initialized when RDMA is enabled; callers must unplug auxiliary devices before freeing `cdev_info`.

## Test/Build Signals
- Build requires IIDC RDMA headers and auxiliary bus support.
- Symbol export validation comes from the RDMA auxiliary driver linking against the exported callbacks.
- Runtime validation includes auxiliary device creation/removal, RDMA driver bind/unbind, qset add/delete, reset requests, filter toggling, MSI-X vector allocation/free, and event delivery during reset/link changes.
