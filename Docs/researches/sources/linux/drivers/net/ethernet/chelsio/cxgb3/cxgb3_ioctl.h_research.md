# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/cxgb3_ioctl.h

## Purpose

`cxgb3_ioctl.h` defines private ioctl command IDs and payload layouts for user-triggered `cxgb3` diagnostics and configuration through `SIOCCHIOCTL`. It covers register/context/descriptor access, memory reads, MTU and PM tables, TCAM/TCB inspection, trace filters, qset parameters, and packet scheduling parameters.

## Important APIs/data structures

The command enum includes `CHELSIO_GETMTUTAB`, `CHELSIO_SETMTUTAB`, `CHELSIO_SET_PM`, `CHELSIO_GET_PM`, `CHELSIO_GET_MEM`, `CHELSIO_LOAD_FW`, `CHELSIO_SET_TRACE_FILTER`, `CHELSIO_SET_QSET_PARAMS`, `CHELSIO_GET_QSET_PARAMS`, `CHELSIO_SET_QSET_NUM`, and `CHELSIO_GET_QSET_NUM`.

Payload structures include `ch_reg`, `ch_cntxt`, `ch_desc`, `ch_mem_range`, `ch_qset_params`, `ch_pktsched_params`, `ch_mtus`, `ch_pm`, `ch_tcam`, `ch_tcb`, `ch_tcam_word`, and `ch_trace`. `TCB_WORDS` derives from `TCB_SIZE`, and memory IDs are `MEM_CM`, `MEM_PMRX`, and `MEM_PMTX`.

## Control flow

The header has no executable control flow. The implied flow is that userspace issues `SIOCDEVPRIVATE` with one of the `CHELSIO_*` commands in the `cmd` field, and the driver dispatches to code that copies, validates, and acts on the matching payload structure.

## Dependencies

The header relies on fixed-width integer types, `NMTUS`, and `TCB_SIZE` if already defined. It provides a fallback `TCB_SIZE` of 128 and defines `SIOCCHIOCTL` as `SIOCDEVPRIVATE`.

## Integration points

This file is the userspace-control boundary for `cxgb3` private operations. It aligns with common driver structures such as MTU tables, PMRX/PMTX/CM memory, SGE qsets, TP trace filters, TCAM/TCB data, and firmware loading.

## Risks

Private ioctls are ABI-sensitive: structure layout, bitfields, and command numbers must remain stable for matching tools. Flexible array `ch_mem_range.buf[]` requires careful length validation. Memory/register/context access can expose or modify sensitive hardware state if validation is weak. Bitfield layout in `ch_trace` is compiler and endian sensitive if shared outside the same ABI assumptions.

## Test/build signals

Build validation includes compilation of driver ioctl handlers and any tools using these definitions. Runtime signals include successful private ioctl dispatch, correct qset get/set behavior, MTU/PM table updates, bounded memory reads, firmware load command handling, trace filter programming, and rejection of malformed lengths or unsupported commands.
