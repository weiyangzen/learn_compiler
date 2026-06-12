# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/vmc/irqsrcs_vmc_1_0.h

## Purpose
This header defines VMC 1.0 and UTCL2 1.0 interrupt source IDs for VM fault and retry conditions. It gives memory-management interrupt code stable names for fault decoding.

## Important APIs/Data Structures
The VMC macros are `VMC_1_0__SRCID__VM_FAULT` (`0`), `VMC_1_0__SRCID__VM_RETRY` (`1`), `VMC_1_0__SRCID__VM_CONTEXT0_ALL` (`256`), and `VMC_1_0__SRCID__VM_CONTEXT1_ALL` (`257`). The UTCL2 macros are `UTCL2_1_0__SRCID__FAULT` (`0`) and `UTCL2_1_0__SRCID__RETRY` (`1`), with retry noted for GFX12.1.

## Control Flow
The file has no control flow. At runtime, VM fault and retry interrupts are decoded by comparing the source ID with these constants, then routed to VM fault reporting, retry handling, or context-specific processing.

## Dependencies
The header is standalone and guarded by `__IRQSRCS_VMC_1_0_H__`.

## Integration Points
The constants integrate with GPUVM, VM fault interrupt handlers, UTCL2 fault/retry reporting, and diagnostics that need to identify whether a fault is global or context-specific.

## Risks
VMC and UTCL2 both use `0` and `1` for fault/retry, but the macro prefixes represent different source domains. Consumers must not compare unqualified IDs without knowing which block emitted the interrupt. Context-all values `256` and `257` are outside the small fault/retry range and should be preserved exactly.

## Test/Build Signals
Compile checks cover macro availability. Runtime validation needs VM fault and retry scenarios, ideally including UTCL2 retry-capable hardware, with logs confirming the correct source-domain interpretation.
