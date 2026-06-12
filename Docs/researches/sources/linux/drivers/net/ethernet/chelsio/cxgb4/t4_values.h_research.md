# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/t4_values.h

## Purpose

`t4_values.h` defines named hardware values used to populate register fields for Chelsio T4-family adapters. While `t4_regs.h` defines where register fields live, this file names common modal encodings such as SGE packet mode, ingress boundaries, fetch burst sizes, host flow-control modes, response descriptor types, congestion-manager modes, mailbox owners, PCIe window shifts, and compressed filter tuple widths.

## Important APIs/Data Structures

- SGE control values include `RXPKTCPLMODE_SPLIT_X`, ingress PCIe/pad boundary shifts and encodings, T6-specific ingress padding values, and ingress packing boundary values.
- Queue/timer values include `SGE_TIMERREGS`, `TIMERREG_COUNTER0_X`, fetch burst minimum/maximum encodings, host flow-control modes, CIDX flush thresholds, update-delivery mode, and response descriptor type encodings.
- Congestion manager macros include `CONMCTXT_CNGTPMODE_*`, `CONMCTXT_CNGCHMAP_*`, `CONMCTXT_CNGTPMODE_CHANNEL_X`, and `CONMCTXT_CNGTPMODE_QUEUE_X`.
- BAR2 user doorbell layout constants define `SGE_UDB_SIZE`, `SGE_UDB_KDOORBELL`, `SGE_UDB_GTS`, and `SGE_UDB_WCDOORBELL`.
- CIM mailbox owner values are `X_MBOWNER_FW` and `X_MBOWNER_PL`.
- PCIe field shift constants include `WINDOW_SHIFT_X` and `PCIEOFST_SHIFT_X`.
- Filter tuple constants define widths for optional compressed filter tuple fields: FCoE, port, VNIC id, VLAN, TOS, protocol, EtherType, MAC match, MPS hit type, and fragmentation.
- Filter subfield macros encode VLAN valid and VNID PF/VF/valid components inside compressed tuple fields.

## Control Flow

There is no runtime control flow. Callers combine these named values with field-position macros from `t4_regs.h` or packet/option macros from related headers. For example, a caller chooses a modal value such as `FETCHBURSTMAX_512B_X`, then places it into the appropriate register field using the matching `_V()` macro from the register map.

## Dependencies

The header has no includes and only uses preprocessor constants/macros. It assumes the caller knows the target register field and supplies the appropriate field encoder from `t4_regs.h` or another companion header.

## Integration Points

This file is a companion to `t4_regs.h` for register programming and to filter/RSS setup code that needs tuple widths and field-internal encodings. It also aligns with `t4_hw.h` response descriptor type names and SGE queue behavior. The BAR2 doorbell constants are used by code mapping per-queue user doorbell pages for T5 and later adapters.

## Risks

- Modal values are generation-sensitive. T6 has distinct fetch-burst and ingress-padding encodings, so using T4/T5 values on T6 can program the wrong behavior.
- Constants are not self-validating; they must be paired with the correct register field.
- Filter tuple widths define layout calculations. Any drift from hardware or firmware expectations can break filter compression, matching, or optional-field parsing.
- Doorbell offsets are chosen to avoid write combining interactions; changing them can affect ordering or batching assumptions.

## Test/Build Signals

Compilation checks only that macro names exist. Runtime validation comes from SGE initialization, queue doorbell behavior, interrupt delivery, RSS/filter setup, congestion manager configuration, mailbox ownership handling, and PCIe memory-window programming. Bad values would typically appear as failed queue setup, missing completions, filter misclassification, wrong response descriptor decoding, or firmware mailbox ownership errors.
