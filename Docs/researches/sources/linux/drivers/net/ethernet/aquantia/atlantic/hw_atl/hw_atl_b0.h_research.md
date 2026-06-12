# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_b0.h

## Purpose
`hw_atl_b0.h` declares B0/B1 Atlantic hardware capabilities, the B0 operation table, aliases for S/B1 variants, and selected B0 functions that are reused by nearby hardware layers.

## Important APIs/Data Structures
- Exported caps: `hw_atl_b0_caps_aqc100`, `aqc107`, `aqc108`, `aqc109`, `aqc111`, and `aqc112`.
- S-variant caps are preprocessor aliases to their non-S B0 capability objects.
- `hw_atl_ops_b0` is the exported ops table; `hw_atl_ops_b1` aliases it.
- Public helper declarations include RSS hash set, offload set, ring start/init/fill/receive/transmit/head-update/stop, RSS control init, MAC address set, flow control, loopback, IRQ control, packet filter, and hardware start.

## Control Flow
The header has declarations only. PCI board lookup selects capability objects and ops aliases. Other hardware files can call the declared helper functions where B0 logic is shared.

## Dependencies
It includes `../aq_common.h` for shared driver and hardware type declarations.

## Integration Points
`aq_pci_func.c` maps many PCI IDs to B0/B1 caps and ops through this header. `hw_atl_b0.c` defines the declared symbols. Generic NIC/vector/ring/PTP code call these methods through `aq_hw_ops`.

## Risks
- B1 is an alias of B0 ops, so any B1-specific behavior requires careful conditional handling inside B0 code or a future separate ops table.
- Publicly declaring many helper functions increases coupling between hardware generations if reused elsewhere.

## Test/Build Signals
Build success requires all declared B0 symbols to resolve. Runtime probe of B0/B1 and S-variant devices should select the intended capability masks and operation table.
