# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_sp_commands.c

## Purpose

`qed_sp_commands.c` builds and posts common slow-path firmware ramrods. It converts driver state into HSI command payloads for PF lifecycle operations, tunnel configuration, DCB/UFP updates, heartbeat, and request initialization. It is the construction layer above the generic SPQ implementation in `qed_spq.c`.

## Important APIs and Data Structures

- `qed_sp_init_request()` obtains an SPQ entry, fills the slow-path element header with opaque CID, command ID, and protocol, records completion mode, initializes completion callback/cookie state, and clears the ramrod payload.
- `qed_sp_destroy_request()` returns an initialized but unposted entry to the SPQ pool or frees an overflow allocation.
- Tunnel helpers translate driver tunnel state to firmware values: `qed_tunn_clss_to_fw_clss()`, `qed_set_pf_update_tunn_mode()`, `qed_set_tunn_cls_info()`, `qed_set_tunn_ports()`, `qed_set_ramrod_tunnel_param()`, `qed_tunn_set_pf_start_params()`, and `qed_tunn_set_pf_update_params()`.
- Hardware tunnel helpers `qed_set_hw_tunn_mode()` and `qed_set_hw_tunn_mode_port()` program GRE, VXLAN, and Geneve enablement and UDP destination ports through lower-level hardware helpers.
- Exported ramrod builders include `qed_sp_pf_start()`, `qed_sp_pf_update()`, `qed_sp_pf_update_ufp()`, `qed_sp_pf_update_tunn_cfg()`, `qed_sp_pf_stop()`, `qed_sp_heartbeat_ramrod()`, and `qed_sp_pf_update_stag()`.

## Control Flow

Each command follows the same pattern: initialize `struct qed_sp_init_data`, call `qed_sp_init_request()` with a common ramrod command, fill the matching `p_ent->ramrod.*` member, and call `qed_spq_post()`. PF start first updates the EQ producer, fills event-ring and consolidation-queue DMA addresses, configures multi-function outer tag settings, personality, SR-IOV VF range, and tunnel parameters, then posts an EBLOCK ramrod. PF update variants use callback completion for DCB, UFP priority, or S-tag updates. Tunnel update routes VF devices to `qed_vf_pf_tunnel_param_update()`, validates PF input, posts a PF update ramrod, and then applies hardware tunnel mode/port settings.

## Dependencies

The file includes Linux type/byteorder/bitops/error/string headers and local driver modules for contexts, DCBX, hardware access, interrupts, register addresses, SPQ declarations, and SR-IOV detection. It depends on firmware HSI structs such as `pf_start_ramrod_data`, `pf_update_ramrod_data`, and tunnel configuration structs. It also calls helper APIs from other files, including `qed_spq_get_entry()`, `qed_spq_post()`, `qed_eq_prod_update()`, `qed_chain_get_*()`, `qed_int_get_sp_sb_id()`, `qed_dcbx_set_pf_update_params()`, hardware tunnel setters, and VF tunnel update code.

## Integration Points

This file is used during PF bring-up and reconfiguration. `qed_sp_pf_start()` integrates SPQ, EQ, ConsQ, multi-function mode, tunnel state, personality selection, and SR-IOV resource publication. `qed_sp_pf_update_tunn_cfg()` integrates PF tunnel changes with both firmware ramrods and direct hardware register programming. `qed_sp_pf_update_stag()` and `qed_sp_pf_update_ufp()` integrate multi-function and UFP state into firmware. The request initializer is shared by this file and SR-IOV VF start/stop command builders.

## Risks

The command builders are sensitive to firmware ABI expectations. Incorrect `opaque_fid`, personality, event-ring DMA addresses, page counts, or tunnel class values can break PF initialization or later completions. Tunnel updates mutate `p_hwfn->cdev->tunnel` before posting; errors after partial state updates may leave software state ahead of hardware state. VF tunnel update behavior is split out via `IS_VF()`, so PF and VF paths must remain compatible. EBLOCK commands can expose SPQ timeout behavior if firmware does not complete.

## Test and Build Signals

Compile coverage requires successful builds of the common driver with `qed_sp.h`, `qed_hsi.h`, and SR-IOV/VF declarations. Runtime signals include successful PF start and stop ramrods, DCBX and UFP update completions, tunnel port/mode changes taking effect, heartbeat ramrod success, and absence of SPQ timeout or firmware return-code errors during these commands.
