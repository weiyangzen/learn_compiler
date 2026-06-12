# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_init_fw_funcs.c

## Purpose
`qed_init_fw_funcs.c` provides firmware and hardware initialization helper routines that compute runtime register values for the Queue Manager, configure tunnel parsing, program GFT filters, set context validation, expose protocol/ramrod names, set RDMA assertion levels, and manage firmware overlay buffers. It bridges high-level QED configuration parameters to the specific runtime register offsets and storm RAM locations consumed by firmware.

## Important APIs and Data Structures
- QM runtime setup APIs: `qed_qm_pf_mem_size`, `qed_qm_common_rt_init`, `qed_qm_pf_rt_init`, `qed_init_pf_wfq`, `qed_init_pf_rl`, `qed_init_vport_wfq`, `qed_init_vport_tc_wfq`, `qed_init_global_rl`, and `qed_send_qm_stop_cmd`.
- Tunnel APIs: `qed_set_vxlan_dest_port`, `qed_set_vxlan_enable`, `qed_set_gre_enable`, `qed_set_geneve_dest_port`, `qed_set_geneve_enable`, and `qed_set_vxlan_no_l2_enable`.
- GFT APIs: `qed_gft_config` and `qed_gft_disable`.
- Context/debug APIs: `qed_enable_context_validation`, `qed_get_protocol_type_str`, `qed_get_ramrod_cmd_id_str`, and `qed_set_rdma_error_level`.
- Overlay APIs: `qed_fw_overlay_mem_alloc`, `qed_fw_overlay_init_ram`, and `qed_fw_overlay_mem_free`.
- Core data structures come from init HSI: `init_qm_*_params`, `qm_rf_pq_map`, `regpair`, `fw_overlay_buf_hdr`, and `phys_mem_desc`.

## Control Flow
QM common init first stores feature enable bits for PF RL, PF WFQ, global RL, and vport WFQ, then computes PBF command queue lines, BTB blocks, and default global rate limiter entries. PF-specific init clears vport first-PQ state, maps other PQs, maps Tx PQs to PF/vport/VOQ/RL state, initializes PF WFQ/RL, initializes vport WFQ, and then programs vport/global rate limiter entries. Values are mostly stored into the runtime init array via `STORE_RT_REG`, while PQ info RAM is written directly through `qed_wr`.

Immediate update APIs write live QM registers for PF/vport WFQ and RL after hardware init. `qed_send_qm_stop_cmd` chunks PQ ranges into 32-bit masks, waits for QM SDM command readiness, writes command fields, and toggles `QM_REG_SDMCMDGO`.

Tunnel helpers modify PRS/NIG/DORQ/PBF registers in coordinated sets. GFT configuration programs PRS CAM and RAM mask lines, optionally using DMAE with a GRC fallback for wide writes. Overlay allocation parses a firmware overlay buffer by storm id and size, allocates coherent memory per storm, copies overlay payloads, and later writes physical addresses into each storm's internal RAM.

## Dependencies
This file depends on `qed_hsi.h`, `qed_hw.h`, `qed_init_ops.h`, `qed_iro_hsi.h`, and `qed_reg_addr.h`. It relies heavily on generated register offsets, IRO macros, firmware HSI structures, `SET_FIELD`/`GET_FIELD`, DMA coherent allocation, and low-level `qed_wr`, `qed_rd`, and `qed_dmae_host2grc`.

## Integration Points
Device load uses the QM runtime helpers before `qed_init_run` consumes the runtime array. Ethernet offload and tunneling flows call the VXLAN/GRE/Geneve helpers. RFS/GFT filter setup uses `qed_gft_config`. RDMA code can use assertion-level programming. Firmware overlay memory is initialized during firmware setup and relies on IRO storm overlay address macros from `qed_iro_hsi.h`.

## Risks
Queue mapping and credit calculations are sensitive to PF ids, VOQ ids, TC masks, and resource counts; invalid values can cause traffic starvation or firmware queue misrouting. Several validation failures return `-1` rather than a standard errno. GFT input validation only logs invalid profile/protocol combinations and continues. Overlay parsing trusts buffer headers enough that malformed sizes or storm ids can abort allocation. Endianness is explicit around DMA/GRC writes and must remain correct.

## Test and Build Signals
Build signals include successful compilation against generated HSI, register, and IRO definitions. Runtime signals include successful PF load, no "Invalid rate limit" or "Invalid WFQ" notices, successful QM stop/release commands, correct tunnel traffic classification, working GFT/RFS filters, and clean overlay allocation/free paths under firmware init and teardown.
