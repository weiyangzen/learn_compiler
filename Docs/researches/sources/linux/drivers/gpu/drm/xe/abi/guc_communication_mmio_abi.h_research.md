# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_communication_mmio_abi.h

## Purpose
This header documents the MMIO-based GuC communication transport used for short HXG messages before or outside CTB operation.

## Important APIs/data structures
- `GUC_MAX_MMIO_MSG_LEN` defines the maximum MMIO HXG message length as 4 dwords.
- The documentation states that host-to-GuC MMIO requests use the `SOFT_SCRATCH(0-3)` MMIO registers.
- The payload is encoded as a generic HXG message even though this header does not include the HXG constants directly.

## Control flow
There is no executable control flow. A host caller writes up to four dwords into scratch registers, triggers the GuC MMIO path elsewhere, and reads or receives the firmware response according to the HXG request/response contract.

## Dependencies
The file has no includes. It depends conceptually on the HXG message ABI and on the GuC register definitions used by the transport implementation.

## Integration points
It is referenced by early GuC action paths such as VF version negotiation, VF reset, and resource-fixup requests that are documented as MMIO HXG messages in related ABI headers.

## Risks
The transport is size-constrained. Callers must not try to send CTB-sized payloads over MMIO, and any action requiring more than four dwords must use another transport. Because the file only defines a size, validation must happen in the send path.

## Test/build signals
Compile signals are limited to inclusion of `GUC_MAX_MMIO_MSG_LEN`. Runtime signals are successful short GuC MMIO requests and rejection or fallback for actions that exceed the four-dword limit.
