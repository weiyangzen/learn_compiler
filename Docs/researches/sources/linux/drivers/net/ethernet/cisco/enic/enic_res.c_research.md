# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_res.c

## Purpose
This file is the ENIC resource and firmware-configuration implementation. It reads vNIC configuration from firmware, sizes and allocates WQ/RQ/CQ/interrupt resources, initializes queue-to-completion and completion-to-interrupt wiring, configures VLAN/RSS/NIC options, and negotiates extended receive CQ entry sizes.

## Important APIs/Data Structures
- `enic_get_vnic_config()` fills `struct vnic_enet_config` and clamps descriptor counts, MTU, and interrupt coalescing values.
- `enic_get_res_counts()`, `enic_alloc_vnic_resources()`, `enic_init_vnic_resources()`, and `enic_free_vnic_resources()` manage the ENIC resource lifecycle.
- `enic_add_vlan()`, `enic_del_vlan()`, `enic_set_nic_cfg()`, `enic_set_rss_key()`, and `enic_set_rss_cpu()` are firmware-command wrappers.
- `enic_ext_cq()` detects and programs 16/32/64-byte receive CQ entries through `CMD_CAPABILITY` and `CMD_CQ_ENTRY_SIZE_SET`.

## Control Flow
Initialization first reads MAC/config fields through `vnic_dev_get_mac_addr()` and `vnic_dev_spec()`, applies defaults and alignment, then counts resources from the vNIC resource table. Allocation loops WQs, RQs, CQs, and interrupt controls, selecting receive CQ descriptor size from `enic->ext_cq`. Initialization wires RQs to low CQ indexes, WQs after the RQs, maps CQs either to interrupt 0 or per-CQ MSI-X vectors, and programs interrupt coalescing. Cleanup unwinds all allocated vNIC resource classes.

## Dependencies
Depends on ENIC state from `enic.h`, descriptor layouts from `wq_enet_desc.h`, `rq_enet_desc.h`, and `cq_enet_desc.h`, generic vNIC alloc/init helpers, firmware command definitions from `vnic_devcmd.h`, NIC config packing from `vnic_nic.h`, and RSS constants from `vnic_rss.h`.

## Integration Points
This is called by the PCI/netdev bring-up path to translate firmware-advertised resources into Linux-side rings. Its WQ/RQ/CQ indexes are consumed by `enic_rq.c` and `enic_wq.c` completion service paths, and its interrupt offsets must match ENIC MSI-X layout helpers.

## Risks
Descriptor counts must remain 32-aligned and within firmware-reported maximums or hardware rings can misbehave. `enic_ext_cq()` uses `fls(a1) - 1`; unexpected zero capability bits would produce an invalid size. Resource allocation is multi-stage, so every new resource must fit the existing cleanup unwind model.

## Test/Build Signals
Build coverage comes from `CONFIG_ENIC` compilation. Runtime signals include dev_info lines reporting MAC, queue counts, interrupt mode, MTU, and CQ entry size, plus dev_err messages for failed firmware commands or missing legacy PBA resources.
