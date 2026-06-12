# Research: sources/linux/drivers/infiniband/hw/hfi1/trace_misc.h

## Purpose

`trace_misc.h` declares miscellaneous HFI1 tracepoints for interrupt source decoding, receive-array CSR writes, and optional fault-injection diagnostics.

## Important APIs/Data Structures

- `TRACE_SYSTEM hfi1_misc` names this trace family.
- `TRACE_EVENT(hfi1_interrupt)` records the device name, decoded interrupt source string, and raw source number.
- `DECLARE_EVENT_CLASS(hfi1_csr_template)` captures a CSR address and value.
- `DEFINE_EVENT(hfi1_write_rcvarray)` records receive-array writes using the CSR template.
- Under `CONFIG_FAULT_INJECTION`, `TRACE_EVENT(hfi1_fault_opcode)` records QP number and opcode selected for fault injection.
- Under `CONFIG_FAULT_INJECTION`, `TRACE_EVENT(hfi1_fault_packet)` records receive packet metadata and error flags for injected packet faults.

## Control Flow

`hfi1_interrupt` calls the interrupt source table callback `is_entry->is_name()` to populate a local string during `TP_fast_assign`, then prints the decoded source. The CSR event simply stores the address and value. Fault events are conditionally compiled and capture either a QP/opcode pair or packet receive metadata.

## Dependencies

- Includes Linux tracepoint and trace sequence headers plus `hfi.h`.
- Uses `DD_DEV_ENTRY()` and `DD_DEV_ASSIGN()` for device-name capture.
- Uses `struct is_table`, `struct rvt_qp`, `struct hfi1_packet`, receive header helpers such as `rhf_err_flags()` and `rhf_egr_index()`, and `dd_from_ibdev()`.
- Fault events depend on `CONFIG_FAULT_INJECTION`.

## Integration Points

- Interrupt handling paths can emit `hfi1_interrupt` to identify source names.
- Expected receive or TID setup paths that program receive-array entries can use `hfi1_write_rcvarray` for hardware programming visibility.
- Fault injection paths can use the conditional events to correlate injected opcode or packet faults with QP and receive context state.

## Risks

- `hfi1_interrupt` depends on `is_entry->is_name()` filling a 64-byte buffer; overly long names are truncated.
- Fault packet tracing dereferences packet context and port/device pointers; it should only be used after packet metadata is initialized.
- Conditional fault events are absent from builds without `CONFIG_FAULT_INJECTION`, so debug scripts must account for that.

## Test/Build Signals

- Build signals include valid interrupt table callback signatures and receive header helper availability.
- Runtime signals include decoded interrupt names, expected receive-array address/value pairs, and fault events only when fault injection is enabled.
