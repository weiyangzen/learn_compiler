# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_dev.h

## Purpose
This header defines the generic vNIC device object, descriptor-ring abstraction, resource references, interrupt mode enum, command proxy state, and exported device/firmware API.

## Important APIs/Data Structures
- `struct vnic_dev` holds PCI device, resource table, devcmd transport state, notify/stats/FW-info DMA buffers, interrupt coalescing conversion data, and private driver pointer.
- `struct vnic_dev_ring` describes coherent descriptor rings with aligned and unaligned bases.
- `struct vnic_dev_bar`, `struct vnic_res`, and `enum vnic_proxy_type` describe BAR and proxy command state.
- Fallback `readq()`/`writeq()` helpers support platforms without native 64-bit MMIO accessors.

## Control Flow
The header encodes the layering contract: drivers register a vNIC with BAR mappings, initialize a command transport, allocate rings/resources, issue firmware commands, then unregister to free cached coherent buffers and transport state.

## Dependencies
Includes `vnic_resource.h` and `vnic_devcmd.h`; users also need PCI, DMA, MMIO, and ENIC logging context.

## Integration Points
Included by all generic vNIC queue/resource files and ENIC-specific code. It is the central ABI between the ENIC Linux driver and Cisco firmware resource/command facilities.

## Risks
`struct vnic_dev` is broad and highly shared; field lifetime assumptions matter across probe, reset, command, and teardown paths. The fallback `writeq()` order is architecture-sensitive and must match hardware expectations.

## Test/Build Signals
Compilation across ENIC objects validates declarations. Runtime checks come from resource discovery, command initialization, and successful descriptor-ring DMA use.
