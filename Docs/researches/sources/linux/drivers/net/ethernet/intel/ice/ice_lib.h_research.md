# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_lib.h

## Purpose

This header exposes the shared ICE VSI library interface used by other driver modules. It declares VSI lifecycle, queue/ring control, interrupt moderation, RSS, TC, VLAN, default-VSI, bandwidth, link, feature-support, security, reset, and L2 tag extraction helpers implemented primarily in `ice_lib.c`.

## Important APIs/Data Structures

- Includes `ice.h` and `ice_vlan.h`, so callers get the core driver types such as `struct ice_pf`, `struct ice_vsi`, `struct ice_hw`, `struct ice_port_info`, `struct ice_q_vector`, `struct ice_ring_container`, `struct ice_tx_ring`, `struct ice_rx_ring`, `struct ice_vsi_ctx`, and `struct ice_vlan`.
- VSI setup/rebuild flags: `ICE_VSI_FLAG_INIT` marks new hardware VSI creation, while `ICE_VSI_FLAG_NO_INIT` marks update/rebuild paths that should not add a fresh VSI.
- L2 tag extraction constants: `ICE_L2TSEL_QRX_CONTEXT_REG_IDX`, `ICE_L2TSEL_BIT_OFFSET`, and `enum ice_l2tsel` select whether stripped first VLAN tag data lands in the L2TAG2 second field or L2TAG1.
- Lifecycle declarations include `ice_vsi_alloc()`, `ice_vsi_setup()`, `ice_vsi_cfg()`, `ice_vsi_rebuild()`, `ice_vsi_decfg()`, `ice_vsi_release()`, `ice_vsi_delete()`, `ice_vsi_free()`, `ice_vsi_close()`, `ice_ena_vsi()`, and `ice_dis_vsi()`.
- Queue/ring declarations include Rx start/stop, LAN/XDP Tx stop, ring resource free, NAPI association, MSI-X configuration, CRC strip configuration, QRX flexible descriptor context programming, and Rx queue activity checks.
- Policy/configuration declarations include RSS LUT/key management, netdev TC and hardware TC configuration, LLDP switch filter helpers, default forwarding VSI helpers, link speed/link state, min/max bandwidth limits, VLAN zero and non-zero VLAN helpers, feature bit helpers, security update callbacks, antispoof callbacks, local loopback, and L2TSEL updates.

## Control Flow

- Callers typically allocate a `struct ice_vsi` with `ice_vsi_alloc()`, fill or pass `struct ice_vsi_cfg_params`, and finish setup through `ice_vsi_setup()` or `ice_vsi_cfg()`.
- During runtime open/close paths, callers use `ice_vsi_cfg_msix()`, `ice_vsi_start_all_rx_rings()`, Tx/Rx resource free helpers, NAPI queue association helpers, and `ice_vsi_close()` / `ice_ena_vsi()` / `ice_dis_vsi()`.
- Reset paths use `ice_is_reset_in_progress()`, `ice_wait_for_reset()`, and `ice_vsi_rebuild()` to coordinate hardware cleanup and reconstruction from cached VSI state.
- Traffic-management paths call `ice_vsi_cfg_tc()` and `ice_vsi_cfg_netdev_tc()` after queues are quiesced, and use `ice_set_min_bw_limit()` / `ice_set_max_bw_limit()` for scheduler bandwidth profiles.
- Filter and VLAN paths call LLDP helpers, default VSI helpers, VLAN zero-filter helpers, non-zero VLAN counters, security update helpers, and local loopback updates to adjust switch and firmware context state.

## Dependencies

- The header depends directly on core ICE driver definitions from `ice.h` and VLAN representations from `ice_vlan.h`.
- It references enums and structures defined elsewhere in the driver, including `enum ice_vsi_type`, `enum ice_disq_rst_src`, `enum ice_feature`, `struct ice_vsi_cfg_params`, and the ring/vector/container types.
- Implementations behind these declarations depend on the ICE hardware/admin-queue layer, queue allocation helpers, netdev/NAPI APIs, VLAN ops, DCB/TC state, SR-IOV VF state, XDP support, firmware feature probing, and register access helpers.
- Because it is a shared header, every prototype is a compile-time contract between `ice_lib.c` and other ICE modules such as base queue setup, netdev operations, SR-IOV, DCB, VLAN, ethtool, reset, and feature-specific code.

## Integration Points

- Other ICE source files include this header to manipulate VSIs without directly reaching into all of `ice_lib.c` internals.
- Netdev and ethtool-facing code can configure RSS, TC, interrupt moderation, queue state, link settings, bandwidth limits, CRC stripping, and statistics through these declarations.
- SR-IOV/VF code integrates through VF VSI setup/release, LLDP handling, antispoof/security updates, VLAN zero handling, and queue stop/rebuild APIs.
- Reset and health paths integrate through nominal-state checks, reset wait helpers, recovery-mode detection, and VSI rebuild declarations.
- Switch/filter paths integrate through LLDP rules, default forwarding VSI state, local loopback, VLAN filters, and L2 tag extraction selection.
- Feature-specific modules can query or mutate `pf->features` through the declared feature-support helpers instead of open-coding bit operations.

## Risks

- This header exports a broad interface over mutable VSI state; callers must respect sequencing assumptions that are not fully expressible in prototypes, such as quiescing queues before TC reconfiguration or holding RTNL before NAPI queue association helpers.
- Several functions return firmware or allocation errors while others intentionally return `void` and log internally. Callers need to know which failures are actionable.
- The `ICE_VSI_FLAG_INIT` versus `ICE_VSI_FLAG_NO_INIT` distinction is small but important; using the wrong flag can select add-VSI versus update-VSI behavior in the implementation.
- The L2TSEL enum maps directly to register bit semantics. Extending or reordering it without updating `ice_vsi_update_l2tsel()` would change hardware descriptor behavior.
- Feature helper bounds checks depend on `enum ice_feature` staying compatible with `ICE_F_MAX`; new features require coordinated enum and initialization updates.

## Test/Build Signals

- Build signal: all prototypes here must match the definitions in `ice_lib.c`, and all include users must see complete declarations for the referenced ICE types.
- Link signal: missing or signature-mismatched implementations will surface at compile/link time because this header is the exported library contract for VSI helpers.
- Runtime signal: callers exercising VSI setup, reset rebuild, queue open/close, RSS, TC, LLDP, VLAN, bandwidth, and link operations indirectly validate that these exported entry points remain coherent.
- Review signal: additions to this header should indicate a helper is genuinely shared across ICE modules; purely private helpers should remain static in `ice_lib.c` to limit cross-file coupling.
