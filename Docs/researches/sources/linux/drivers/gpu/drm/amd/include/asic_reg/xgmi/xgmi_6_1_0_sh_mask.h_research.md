# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/xgmi/xgmi_6_1_0_sh_mask.h

## Purpose

`xgmi_6_1_0_sh_mask.h` defines the bit positions and masks for the XGMI 6.1.0 `PCS_XGMI3X16_PCS_ERROR_STATUS` register. It is a generated-style bitfield header used to decode or construct the 32-bit PCS error-status value for this newer XGMI register generation.

Compared with the XGMI 4.0.0 mask header in this work item, this file exposes a broader set of PCS error flags and does not define a high-byte BER accumulator field. It treats bits through `RxCMDPktErr` as individual error/status flags.

## Important APIs/Data Structures

There are no functions, structs, enums, or mutable data. The public interface is the macro set guarded by `_xgmi_6_1_0_SH_MASK_HEADER`.

For each field, `PCS_XGMI3X16_PCS_ERROR_STATUS__<FIELD>__SHIFT` defines the bit position and `PCS_XGMI3X16_PCS_ERROR_STATUS__<FIELD>_MASK` defines the mask.

The fields cover basic link errors (`DataLossErr`, `TrainingErr`, `CRCErr`, `BERExceededErr`), flow-control and receive-FIFO errors (`FlowCtrlAckErr`, `RxFifoUnderflowErr`, `RxFifoOverflowErr`, `FlowCtrlCRCErr`), transmit/data integrity errors (`TxVcidDataErr`, replay-buffer parity, data parity), replay/elastic FIFO errors, deskew, startup and recovery errors, replay-attempt and sync-header errors, transmit/receive replay timeouts, link-subsystem transmit/receive timeouts, and `RxCMDPktErr`.

## Control Flow

There is no executable control flow. Consumers read the matching XGMI 6.1.0 PCS error-status register through an address definition supplied elsewhere, then test fields with the masks or extract them using the shifts.

The file's order is mechanical: all shift macros appear first, followed by all mask macros for the same fields. This supports compile-time substitution in common read-modify-write or diagnostic patterns.

## Dependencies

The header has no direct includes and depends only on the preprocessor. It is intended to be paired with the XGMI 6.1.0 address/offset definitions from the same generated register family.

Consumers depend on AMDGPU register access helpers and must know the register access type from hardware documentation. This header does not identify whether each bit is sticky, write-one-to-clear, read-only, or writable.

## Integration Points

This header integrates with XGMI 6.1.0 link diagnostics, RAS reporting, error logging, and recovery policy. It gives driver code symbolic names for newer PCS error causes such as flow-control acknowledgement failures, replay timeouts, sync-header errors, and command-packet errors.

It also acts as a versioned hardware contract. Code written for XGMI 4.0.0 cannot assume the same field set or BER accumulator layout when targeting XGMI 6.1.0.

## Risks

A wrong bit definition can misclassify hardware failures and may lead recovery code toward the wrong action. Multi-generation confusion is a specific risk because this header shares many field names with older XGMI/WAFL PCS error-status files but adds, removes, and renames fields.

The header does not encode side effects. If any error bit is sticky or write-one-to-clear, consumers must avoid naive whole-register writes based only on these masks. Since high bits are still within a 32-bit register value, consumers should use unsigned 32-bit storage to avoid sign-extension or formatting surprises.

## Test/Build Signals

Build signals are successful compilation of code that includes this header and references the `PCS_XGMI3X16_PCS_ERROR_STATUS` field macros. Local testing is limited because the file is macro-only.

Useful validation includes generated-register database comparison, static consistency checks between each mask and shift, and runtime link-error diagnostics on XGMI 6.1.0 hardware confirming that flow-control, replay-timeout, sync-header, and command-packet errors decode correctly.
