# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_a0.h

## Purpose
`hw_atl_a0.h` declares the A0 hardware capability objects and operation table used by PCI probe to bind supported A0 devices to the generic Atlantic NIC layer.

## Important APIs/Data Structures
- `hw_atl_a0_caps_aqc100`, `hw_atl_a0_caps_aqc107`, `hw_atl_a0_caps_aqc108`, and `hw_atl_a0_caps_aqc109` are exported `aq_hw_caps_s` objects.
- `hw_atl_ops_a0` is the exported `aq_hw_ops` implementation for A0 hardware.

## Control Flow
The header has declarations only. During PCI probe, board-revision lookup selects these symbols for matching A0 device/revision pairs; the NIC layer later calls through the ops table.

## Dependencies
It includes `../aq_common.h` for shared hardware structure declarations.

## Integration Points
`aq_pci_func.c` includes this header and references all exported capability structures and `hw_atl_ops_a0`. `hw_atl_a0.c` defines the declared objects.

## Risks
- Device support depends on the header declarations staying aligned with definitions and board table entries.
- Adding a new A0-like device requires both a capability definition and a PCI board-table mapping.

## Test/Build Signals
Build success ensures exported A0 symbols resolve. Runtime probe of A0 device IDs should select these caps and ops rather than B0/ATL2 paths.
