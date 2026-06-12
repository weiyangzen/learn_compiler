# Research: sources/linux/drivers/net/ethernet/intel/ice/virt/queues.c

## Purpose
`virt/queues.c` implements virtchnl queue management for VFs. It validates and handles requests to configure, enable, disable, and request queue pairs; configure IRQ maps; set per-queue bandwidth; and configure Tx quanta.

## Important APIs/Data Structures
Public handlers are `ice_vc_get_max_frame_size`, `ice_vc_ena_qs_msg`, `ice_vc_dis_qs_msg`, `ice_vc_cfg_irq_map_msg`, `ice_vc_cfg_q_bw`, `ice_vc_cfg_q_quanta`, `ice_vc_cfg_qs_msg`, and `ice_vc_request_qs_msg`. Internal helpers validate queue IDs/ring lengths/bitmaps, configure queue bandwidth and quanta profiles, enable queue interrupts, disable single Tx queues, and map VF vectors to Rx/Tx rings. It uses `virtchnl_queue_select`, `virtchnl_irq_map_info`, `virtchnl_vsi_queue_config_info`, `virtchnl_queues_bw_cfg`, `virtchnl_quanta_cfg`, and `virtchnl_vf_res_request`.

## Control Flow
Queue configuration verifies VF active state and VSI ID, validates queue counts and ring sizes, checks CRC stripping capability constraints, programs Tx rings, programs Rx rings including max frame size and RXDID selection, writes Rx flex descriptor context, and rolls back configured queues on error. Enabling queues validates bitmaps, starts Rx rings, enables queue interrupts, and updates `vf->rxq_ena`, `vf->txq_ena`, and `ICE_VF_STATE_QS_ENA`. Disabling queues stops selected Tx rings and either batches all-Rx stop or stops individual Rx rings, then clears state when no queues remain. IRQ map configuration rejects vector 0 queue mappings and binds rings to queue vectors. Queue bandwidth and quanta handlers validate resource bounds and program scheduler/hardware profile state. Queue request can grant by setting `num_req_qs` and resetting the VF, or return the maximum available.

## Dependencies
The file includes `virtchnl.h`, `queues.h`, `ice_vf_lib_private.h`, `ice.h`, `ice_base.h`, and `ice_lib.h`. It depends on VF state helpers, VSI queue maps, ring configuration functions, interrupt programming helpers, LAG reset coordination, scheduler bandwidth/quanta APIs, RXDID support, and virtchnl response sending.

## Integration Points
Virtchnl dispatch calls these handlers for queue-related opcodes. VF reset clears queue bitmaps and disables queues through helpers in `ice_vf_lib.c`. Link reporting depends on queue enabled state. PTP/Rx flex descriptor capabilities affect RXDID and timestamp context setup.

## Risks
Queue IDs are VF-relative but must map safely into PF/VSI rings. Error rollback in `ice_vc_cfg_qs_msg` uses the current loop index and assumes `vsi` is valid on the error path. CRC disable is only legal with negotiated CRC offload and no VLAN stripping. IRQ vector 0 is reserved for non-queue/OICR use. Quanta profile allocation increments PF usage and has limited per-PF profile space.

## Test/Build Signals
Test invalid and valid ring lengths, queue IDs, queue counts, IRQ vector maps, CRC disable requests, RXDID selection, PTP timestamp flag, enable/disable all and partial queues, queue request grant/deny behavior, bandwidth bounds versus VF min/max rates, quanta size bounds/alignment, and queue config rollback after injected failures.
