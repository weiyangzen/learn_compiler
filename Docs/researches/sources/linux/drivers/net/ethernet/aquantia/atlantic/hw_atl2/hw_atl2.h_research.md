# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2.h

## Purpose
This header exposes the public ATL2 hardware entry points to the rest of the Atlantic driver. It is intentionally small and acts as the bridge from device matching code to ATL2 capability and operation tables.

## Important APIs/Data Structures
The header declares three `struct aq_hw_caps_s` instances: `hw_atl2_caps_aqc113`, `hw_atl2_caps_aqc115c`, and `hw_atl2_caps_aqc116c`. It also declares `hw_atl2_ops`, the `struct aq_hw_ops` implementation used for ATL2 devices.

## Control Flow
There is no executable control flow. Consumers include this file, select the correct capabilities for a detected device, and attach `hw_atl2_ops` so the common hardware core calls ATL2-specific callbacks.

## Dependencies
The header includes `aq_hw.h`, which provides the definitions for `struct aq_hw_caps_s` and `struct aq_hw_ops`. It depends on the implementation in `hw_atl2.c` for the declared objects.

## Integration Points
The integration point is device binding: PCI or platform matching code can refer to these declarations without needing ATL2 internal register details. This separates the public ATL2 driver contract from private constants in `hw_atl2_internal.h` and register accessors in `hw_atl2_llh.h`.

## Risks
The main risk is declaration/definition drift. If a caps object or ops table is renamed in `hw_atl2.c` without updating this header, device binding fails at build or link time. Because no feature detail is exposed here, consumers must include the correct private headers only when they need implementation internals.

## Test/Build Signals
Compilation and linking of the Atlantic driver are the primary signals. A successful build confirms that all exported ATL2 capability and ops symbols are defined exactly once and visible to the device matching code.
