# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/t4_hw.h

## Purpose

`t4_hw.h` is a hardware-geometry and fixed-layout header for the Chelsio T4 Ethernet driver family. It names device-wide constants such as channel counts, queue/context sizes, mailbox length, RSS table sizes, flash layout, response descriptor fields, and SFP/SFF I2C offsets. It does not implement behavior; it gives other driver code stable numeric contracts for talking to the adapter hardware and firmware.

## Important APIs/Data Structures

- Top-level hardware constants define capacities and ABI sizes: `NCHAN`, `MAX_MTU`, `EEPROMSIZE`, `RSS_NENTRIES`, `T6_RSS_NENTRIES`, `TCB_SIZE`, `MBOX_LEN`, `TRACE_LEN`, and `FILTER_OPT_LEN`.
- CIM and logic analyzer constants describe debug buffer dimensions, including `CIM_NUM_IBQ`, `CIM_NUM_OBQ`, `CIMLA_SIZE`, `TPLA_SIZE`, and `ULPRX_LA_SIZE`.
- `enum ctxt_type` identifies SGE context classes: egress, ingress, FLM, and CNM.
- `enum pcie_memwin` identifies adapter PCIe memory windows for NIC, RDMA, iSCSI/FCoE, and storage users.
- `struct sge_qstat` is the queue status entry layout written by hardware, carrying queue id plus consumer/producer indices in big-endian fields.
- `struct rsp_ctrl` describes the trailing control area of response descriptors, including packed buffer length, queue id, response type, and generation information.
- Field macros such as `RSPD_NEWBUF_*`, `RSPD_LEN_*`, `RSPD_QID_*`, `RSPD_TYPE_*`, `QINTR_CNT_EN_*`, and `QINTR_TIMER_IDX_*` encode and decode descriptor and interrupt-deferral fields.
- Flash section constants define start sectors and maximum sizes for expansion ROM, iBFT, boot configuration, firmware, bootstrap firmware, iSCSI/FCoE crash data, and firmware configuration.
- SFP/SFF constants define EEPROM device addresses and offsets for diagnostics and revision checks.

## Control Flow

There is no runtime control flow in this header. The effective flow is compile-time selection of constants and macro expansion by code which allocates queues, parses response descriptors, programs interrupt timers, probes flash sections, or reads module EEPROM data. The flash layout block derives byte addresses from sector numbers using temporary `FLASH_START()` and `FLASH_MAX_SIZE()` macros, then undefines those helpers to avoid leaking generic names.

## Dependencies

The header includes `<linux/types.h>` for fixed-width Linux integer and endian-qualified types such as `__be32`, `__be16`, `__be64`, and `__u64`. It also uses `BIT()` in SFP diagnostics macros, so users normally include it in the Linux kernel environment where bit helpers are available.

## Integration Points

This file is consumed by Chelsio cxgb4 code that needs hardware dimensions, queue response parsing, mailbox sizing, PCIe memory-window identifiers, flash offsets, and transceiver EEPROM offsets. It aligns with `t4_regs.h` for register programming, `t4_msg.h` for CPL/firmware message payloads, and `t4_tcb.h` for TCB sizing and field updates.

## Risks

- Constants are hardware ABI values; changing them can break queue programming, firmware mailbox exchange, descriptor parsing, or flash access.
- The response descriptor macros assume specific bit positions and endianness conversion at call sites; incorrect conversion before applying `_G()` macros would decode wrong queue ids or lengths.
- Flash offsets are fixed sector-level contracts. Misusing `FLASH_FW_*` or `FLASH_CFG_*` boundaries could overwrite firmware, boot data, or crash data.
- Some names are broad, such as `BUSY`-style or `OP`-style names in companion headers; this file avoids most of those but still relies on inclusion ordering for helper macros like `BIT()`.

## Test/Build Signals

Build failures would appear as missing Linux type or bit-helper definitions, incompatible field names at call sites, or compile-time misuse of enum constants. Runtime signals are more hardware-oriented: bad queue ids in completions, mailbox size mismatches, incorrect interrupt coalescing, failed flash reads/writes, or incorrect SFP diagnostics reads. No standalone unit tests are implied by the header itself; validation comes from compiling cxgb4 and exercising probe, queue setup, firmware access, and link-module diagnostics.
