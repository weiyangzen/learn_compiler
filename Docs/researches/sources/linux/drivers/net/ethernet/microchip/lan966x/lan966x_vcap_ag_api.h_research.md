# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_vcap_ag_api.h

## Purpose

`lan966x_vcap_ag_api.h` is the small generated public header for LAN966x VCAP metadata. It exposes the generated VCAP descriptions and statistics table to the rest of the driver while hiding the large static field/action layout arrays inside `lan966x_vcap_ag_api.c`.

## Important APIs/Data Structures

- Include guard `__LAN966X_VCAP_AG_API_H__` prevents duplicate inclusion.
- `#include "vcap_api.h"` provides the declarations of `struct vcap_info` and `struct vcap_statistics`.
- `extern const struct vcap_info lan966x_vcaps[];` exports the LAN966x IS1, IS2, and ES0 VCAP capability table.
- `extern const struct vcap_statistics lan966x_vcap_stats;` exports the LAN966x VCAP name/statistics metadata.

## Control Flow

This header contains no runtime control flow. It only declares two constant objects defined by `lan966x_vcap_ag_api.c`. C files include this header when they need to register or inspect the LAN966x generated VCAP metadata.

## Dependencies

- The generic VCAP API header must be available and define the VCAP metadata structures.
- The corresponding `lan966x_vcap_ag_api.c` translation unit must be linked, otherwise the extern objects remain unresolved.

## Integration Points

- VCAP initialization code uses `lan966x_vcaps[]` and `lan966x_vcap_stats` to create the LAN966x VCAP control instance.
- `lan966x_vcap_debugfs.c` includes this header so debug output can reference generated VCAP names and type-specific information.
- TC flower, PTP traps, and other VCAP users depend indirectly on the data exposed here through the generic VCAP control path.

## Risks

- The header is generated and should remain synchronized with `lan966x_vcap_ag_api.c`.
- Changing object names or constness would break all VCAP initialization and debug consumers.
- Including only this header does not provide any register access or runtime rule manipulation; consumers still need the generic VCAP API and LAN966x implementation.

## Test/Build Signals

- Build signal: every C file including this header should compile with `vcap_api.h` available.
- Link signal: the final driver object should resolve `lan966x_vcaps` and `lan966x_vcap_stats` from `lan966x_vcap_ag_api.c`.
- Runtime signal: VCAP initialization should report three LAN966x VCAP blocks and debugfs should be able to print their generated names.
