# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_sriov.h

## Purpose
`bnxt_sriov.h` declares the SR-IOV interface used by the BNXT driver and defines small constants/macros needed by PF/VF forwarding and VF resource configuration. It is the public local contract for `bnxt_sriov.c`.

## Important APIs and Data Structures
- Forwarded HWRM size guard macros are `BNXT_FWD_RESP_SIZE_ERR()`, `BNXT_EXEC_FWD_RESP_SIZE_ERR()`, and `BNXT_REJ_FWD_RESP_SIZE_ERR()`. They compare encapsulated message size against the corresponding HWRM request structure layout before copying VF request/response payloads.
- VF resource policy constants are `BNXT_VF_MIN_RSS_CTX`, `BNXT_VF_MAX_RSS_CTX`, `BNXT_VF_MIN_L2_CTX`, and `BNXT_VF_MAX_L2_CTX`.
- Declared APIs cover user-visible VF configuration, SR-IOV hardware setup/teardown, forwarded VF request processing, and VF-side MAC approval/update.
- The header does not define `struct bnxt_vf_info` itself; callers are expected to include the broader BNXT core definitions.

## Control Flow
- Callers include this header to route VF netdevice ndo operations to `bnxt_set_vf_*()` and `bnxt_get_vf_config()`.
- PCI SR-IOV setup enters through `bnxt_sriov_configure()` and lower-level hardware provisioning through `bnxt_cfg_hw_sriov()`.
- Reset/unload paths can call `__bnxt_sriov_disable()` directly.
- VF forwarded-command events are serviced by `bnxt_hwrm_exec_fwd_req()`, while VF MAC state is maintained by `bnxt_approve_mac()` and `bnxt_update_vf_mac()`.

## Dependencies
- The declarations assume Linux networking types such as `struct net_device`, `struct ifla_vf_info`, `struct pci_dev`, `__be16`, and `u8`.
- The size macros depend on HWRM structure definitions from `linux/bnxt/hsi.h` being visible before macro use.
- The functions use BNXT core types `struct bnxt` and `struct bnxt_vf_info`.

## Integration Points
- Included by `bnxt_sriov.c` for implementations and by other BNXT modules that need SR-IOV behavior, including TC flow code for VF representor FIDs and core driver paths that manage SR-IOV lifecycle.
- The size macros are tightly coupled to the VF forwarded-request implementation in `bnxt_sriov.c`.
- Constants feed the VF resource reservation HWRM requests in `bnxt_cfg_hw_sriov()` and related helpers.

## Risks
- HWRM ABI layout changes can invalidate the offset-based size macros; stale guards could reject valid messages or allow overlarge copies.
- Because the header exposes functions unconditionally, build configurations without `CONFIG_BNXT_SRIOV` rely on matching stub implementations in `bnxt_sriov.c`.
- Resource constants are policy decisions. Changing them affects how many VFs can be enabled and what minimum hardware contexts firmware receives.

## Test and Build Signals
- Compile both SR-IOV and non-SR-IOV configurations to verify prototypes match implementations and stubs.
- Any HWRM header update should be followed by compile checks around the size macros and runtime forwarding tests for VF MAC, link, and L2 filter requests.
