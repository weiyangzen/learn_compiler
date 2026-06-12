# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_dcb.c

## Purpose
`bnxt_dcb.c` implements Data Center Bridging support for the bnxt driver when `CONFIG_BNXT_DCB` is enabled. It exposes IEEE DCB netlink callbacks for ETS, PFC, DCBX mode, and application priority mappings, and translates those requests into HWRM queue and structured-data commands.

## Important APIs/Data Structures
The exported APIs are `bnxt_dcb_init()` and `bnxt_dcb_free()`. The primary kernel integration object is `static const struct dcbnl_rtnl_ops dcbnl_ops`, installed into `bp->dev->dcbnl_ops`.

The implementation operates on kernel DCB structures `struct ieee_ets`, `struct ieee_pfc`, and `struct dcb_app`. Driver state is cached in `bp->ieee_ets`, `bp->ieee_pfc`, `bp->dcbx_cap`, `bp->max_dscp_value`, `bp->q_info`, `bp->tc_to_qidx`, `bp->max_tc`, and `bp->max_lltc`.

Firmware translation uses `struct bnxt_cos2bw_cfg` and `struct bnxt_dscp2pri_entry` from `bnxt_dcb.h`, HWRM queue commands for priority-to-COS, COS-to-bandwidth, PFC enablement, DSCP capabilities, and DSCP-to-priority programming, plus structured-data commands for DCBX application entries.

## Control Flow
Initialization in `bnxt_dcb_init()` exits for old HWRM specs, queries DSCP capability, sets IEEE DCBX capability flags, selects host-managed or firmware-managed DCBX based on PF/VF and firmware LLDP/DCBX agent capabilities, then installs `dcbnl_ops`.

ETS get either returns cached `bp->ieee_ets` or, for firmware-managed mode, allocates a cache and populates it from `HWRM_QUEUE_COS2BW_QCFG` and `HWRM_QUEUE_PRI2COS_QCFG`. ETS set validates traffic-class mapping and bandwidth, configures Linux multi-queue TC state through `bnxt_setup_mq_tc()`, programs COS bandwidth and priority mapping through HWRM, and updates the cache.

PFC get reads cached enablement or queries firmware, then augments the result with PFC request/indication counters from port stats when available. PFC set validates host-managed IEEE mode and pause support, ensures a cache exists, remaps lossless traffic classes onto lossless hardware queues when needed, programs PFC priority enable flags, and updates the cache.

Application set/delete first update the kernel DCB app table. RoCE ethertype and UDP destination port mappings are mirrored into firmware structured DCBX app data. DSCP app mappings are validated against queried DSCP capability and programmed with `HWRM_QUEUE_DSCP2PRI_CFG`.

DCBX mode set rejects firmware-managed mode changes, VF host mode, firmware LLDP agent conflicts, CEE mode, and non-IEEE host mode, then updates `bp->dcbx_cap`.

## Dependencies
This file depends on netdevice/DCB/rtnl APIs, RDMA protocol constants, Broadcom HWRM request helpers, hardware interface constants, and core bnxt helpers such as `bnxt_close_nic()`, `bnxt_open_nic()`, and `bnxt_setup_mq_tc()`. It is conditionally compiled under `CONFIG_BNXT_DCB`; otherwise `bnxt_dcb_init()` and `bnxt_dcb_free()` are empty stubs.

## Integration Points
The netlink-facing integration is `dev->dcbnl_ops`. Firmware integration is entirely through HWRM. Queue remapping integrates with the NIC open/close lifecycle because changing traffic-class-to-queue mapping may require reopening the device. PFC stats integrate with `bp->port_stats.hw_stats` and port-stat offsets from `bnxt.h`.

RoCE app mappings integrate with RDMA behavior by recognizing `ETH_P_IBOE` and `ROCE_V2_UDP_DPORT`. DSCP support is gated by HWRM spec and PF-only queue DSCP capability.

## Risks
The `bnxt_ets_validate()` loops compare mappings against `bp->max_tc`; off-by-one semantics matter because `ets->prio_tc[]` is a TC index but `max_tc` is a count. Invalid mappings can otherwise program nonexistent queue IDs.

`bnxt_queue_remap()` closes and reopens a running NIC. Failures during reopen or HWRM reprogramming can leave DCB state partially updated or traffic interrupted.

PFC remapping assumes enough lossless queues exist for requested lossless TCs. It rejects excessive lossless TC count, but hardware queue profile discovery must be correct for the remap to be safe.

Structured DCBX app updates read, mutate, and write a bounded list of up to `IEEE_8021QAZ_MAX_TCS` entries. Firmware count and layout validation are important to avoid losing unrelated app entries.

## Test/Build Signals
Build with `CONFIG_BNXT_DCB=y` should compile the full netlink callback table; builds without it should compile stub init/free functions. Runtime signals include `dcbtool`/`lldptool` or netlink ETS/PFC get/set success, rejection of unsupported CEE or firmware-managed changes, PFC stats reporting, RoCE app mapping persistence, DSCP mapping support only when firmware advertises it, and successful NIC reopen after lossless queue remapping.
