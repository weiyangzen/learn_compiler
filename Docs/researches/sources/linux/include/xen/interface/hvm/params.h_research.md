# Research: sources/linux/include/xen/interface/hvm/params.h

## Purpose
This header assigns HVM parameter indices and value encodings used with `HVMOP_set_param` and `HVMOP_get_param`. These parameters configure event-channel callbacks, xenstore, I/O request pages, timer behavior, HPET, identity page tables, device model domain, ACPI state, VM86 TSS, VPT alignment, and debug console transport.

## Important APIs/Data Structures
The important API surface is the `HVM_PARAM_*` macro namespace. `HVM_PARAM_CALLBACK_IRQ` has architecture-specific type encodings: GSI, PCI INTx, x86 vector, and ARM PPI. Timer modes are `HVMPTM_delay_for_missed_ticks`, `HVMPTM_no_delay_for_missed_ticks`, `HVMPTM_no_missed_ticks_pending`, and `HVMPTM_one_missed_tick_pending`. `HVM_NR_PARAMS` currently defines the count as 19.

## Control Flow
Consumers pass these indices in `struct xen_hvm_param` from `hvm_op.h`. Boot and device setup paths typically set store/event-channel parameters, callback delivery, and I/O request frame parameters before relying on those services.

## Dependencies
It includes `xen/interface/hvm/hvm_op.h`, which defines the `xen_hvm_param` operation payload. Architecture preprocessor checks select vector versus PPI callback encodings.

## Integration Points
The parameter indices integrate with event-channel delivery, xenstore connection setup, HVM I/O request handling, timer emulation, ACPI state, and console setup. `HVM_PARAM_CALLBACK_TYPE_VECTOR` should be paired with `XENFEAT_hvm_callback_vector` support.

## Risks
The `value` field packs different formats by parameter and callback type, so incorrect bit packing can silently disable interrupts or target the wrong device line. Some parameters are x86-only; portable code must not assume all indices are meaningful everywhere.

## Test/Build Signals
Build coverage should include x86 and ARM conditional callback encodings. Runtime signals include successful xenstore/event-channel setup, working callback IRQ delivery, valid I/O request pages, and timer behavior matching selected mode.
