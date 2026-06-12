# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4vf/t4vf_common.h

## Purpose

`t4vf_common.h` is the central shared interface for the Chelsio T4/T5 virtual-function driver. It defines VF-visible chip IDs, firmware capability representations, link configuration state, adapter parameter containers, mailbox logging structures, RSS configuration formats, VF resource limits, and prototypes for the VF hardware/firmware helper functions implemented mainly in `t4vf_hw.c` and consumed by data-path code such as `sge.c`.

## Important APIs and Data Structures

- Chip helpers include `CHELSIO_CHIP_CODE()`, `CHELSIO_CHIP_VERSION()`, `CHELSIO_CHIP_RELEASE()`, `enum chip_type`, `CHELSIO_PCI_ID_VER()`, and `is_t4()`.
- `FW_LEN16()` converts firmware command structure sizes into firmware `len16` encoding.
- `struct t4vf_port_stats` carries per-VF TX/RX counters returned from firmware.
- `struct link_config` records port capabilities, advertised/peer capabilities, actual speed, flow control, FEC, autonegotiation, link state, and link-down reason.
- `struct dev_params`, `struct sge_params`, `struct vpd_params`, `struct arch_specific_params`, `struct rss_params`, `union rss_vi_config`, `struct vf_resources`, and `struct adapter_params` store adapter-level hardware/firmware parameters.
- `struct mbox_cmd` and `struct mbox_cmd_log` describe the firmware mailbox command/reply log, with `mbox_cmd_log_entry()` providing indexed access.
- Function prototypes expose mailbox access, adapter preparation, parameter queries, RSS programming, VI allocation/enabling, MAC filtering, statistics, queue free operations, port updates, firmware reply handling, and VF ACL retrieval.

## Control Flow

This header does not execute control flow by itself, but it defines the contracts used during VF bring-up and operation. Adapter setup code fills `adapter->params` by calling declared helpers like `t4vf_get_dev_params()`, `t4vf_get_sge_params()`, `t4vf_get_vpd_params()`, `t4vf_get_rss_glb_config()`, and `t4vf_get_vfres()`. Port initialization then allocates/enables VIs and populates `struct link_config`. The data path uses the resulting SGE and link parameters for queue sizing, packet alignment, doorbells, and feature decisions.

Mailbox control is exposed through `t4vf_wr_mbox()` for sleeping contexts and `t4vf_wr_mbox_ns()` for non-sleeping contexts, both wrapping `t4vf_wr_mbox_core()`. Higher-level helpers build firmware commands and use these wrappers to communicate with firmware.

## Dependencies

The header includes PF-shared Chelsio hardware and firmware definitions from `../cxgb4/t4_hw.h` and `../cxgb4/t4fw_api.h`, then includes the VF adapter definition via `adapter.h`. It depends on firmware bitfield macros for port capabilities, RSS fields, and command lengths. Consumers also need Linux kernel types such as `u8`, `u16`, `u32`, `u64`, `bool`, and network-facing structures like `struct adapter` and `struct port_info`.

## Integration Points

- Included by `sge.c` for SGE parameters, chip helpers, mailbox wrappers, and queue firmware APIs.
- Included by `t4vf_hw.c` as the public declaration point for the hardware/firmware helper implementation.
- Provides the data model used by adapter probe, port setup, ethtool/statistics paths, and firmware event handling.
- Bridges old 16-bit and newer 32-bit firmware port capability models through typedefs and capability-support flags.

## Risks

- Structure fields mirror firmware contracts; incorrect bit widths or endian assumptions can silently corrupt firmware commands or decoded replies.
- `struct adapter_params` aggregates many initialization dependencies, so using fields before their corresponding query helper has run can produce bad queue or link programming.
- `link_config` tracks requested, advertised, and actual state separately; callers must update the correct field to avoid misleading ethtool or link behavior.
- The mailbox log uses variable-length storage after `struct mbox_cmd_log`; allocation size and indexing must match `log->size`.
- Firmware capability support (`FW_CAPS_UNKNOWN`, `FW_CAPS16`, `FW_CAPS32`) must be resolved before interpreting port information.

## Test and Build Signals

Build signals include successful compilation of all `cxgb4vf` objects that include this header and no type/prototype drift against `t4vf_hw.c`. Runtime signals include correct chip identification, sane SGE parameter dumps, successful mailbox command logging, valid RSS mode parsing, accurate port statistics, and link state/speed/FEC reporting that matches firmware events.
