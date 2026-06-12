# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_ibdev.c

## Purpose
`ionic_ibdev.c` is the module and auxiliary-driver entry point for the Ionic RoCE HCA. It creates the RDMA `ib_device`, publishes core verbs/device operations, reports device and port attributes, initializes resource allocators and admin/stat subsystems, and unregisters the device on auxiliary removal.

## Important APIs/Data Structures
The main lifecycle functions are `ionic_create_ibdev()`, `ionic_destroy_ibdev()`, `ionic_aux_probe()`, `ionic_aux_remove()`, `ionic_mod_init()`, and `ionic_mod_exit()`. Query callbacks include `ionic_query_device()`, `ionic_query_port()`, `ionic_get_link_layer()`, `ionic_query_pkey()`, `ionic_modify_device()`, `ionic_get_port_immutable()`, and `ionic_get_dev_fw_str()`.

The important static data is `ionic_dev_ops`, which binds uverbs context, PD, AH, MR/MW, CQ, QP, datapath, query, mmap, and sysfs operations to the RDMA core. Device attributes expose `hw_rev` and `hca_type`.

## Control Flow
Module init creates the Ionic event workqueue and registers an auxiliary driver named `rdma`. Probe receives an `ionic_aux_dev`, allocates an `ionic_ibdev`, fills LIF configuration, initializes xarrays and resource ID allocators, resets RDMA device command state, creates RDMA admin queues, fills `ib_device` identity and netdev binding, attaches ops, initializes stats, and registers the IB device. Remove kills the admin path, unregisters the IB device, cleans stats/admin/resources/xarrays, and deallocates the RDMA object.

Query paths derive most limits from `lif_cfg`: QP/CQ/MR/AH counts, page-size support, WQE SGE capacities, firmware/ASIC identifiers, MTU, GID/PKEY sizes, and RoCE UDP encapsulation capability. Port state is inferred from the underlying netdev running/carrier state.

## Dependencies
The file depends on PCI, auxiliary bus, netdev address helpers, RDMA core registration, and Ionic LIF configuration. It imports the net Ionic namespace with `MODULE_IMPORT_NS("NET_IONIC")`. It relies on control-path implementations declared in `ionic_ibdev.h` but defined elsewhere, and on `ionic_stats_init()` from `ionic_hw_stats.c`.

## Integration Points
This file is the bridge between the Ethernet Ionic driver and RDMA core. `ionic_fill_lif_cfg()` extracts hardware capabilities from the parent LIF. `ib_device_set_netdev()` binds port 1 to the netdev for GID and link-layer behavior. `ib_set_device_ops()` exposes the rest of the Ionic RDMA files to userspace and kernel verbs consumers. Auxiliary bus matching uses the `ionic.rdma` device id.

## Risks
Resource teardown ordering is important: admin work must be killed before unregistering and destroying queues/resources. Attribute queries call `ib_device_get_netdev()` and assume a valid netdev for port 1. `ibdev->num_comp_vectors` subtracts two reserved EQs, so small `eq_count` values would be hazardous. The ops table contains a duplicate `.map_mr_sg` assignment in this snapshot. Limits such as `max_mr_size` and `max_fast_reg_page_list_len` depend directly on firmware-provided `npts_per_lif`.

## Test/Build Signals
Build signals include successful module compilation, auxiliary-driver registration, and all referenced ops resolving. Runtime signals include auxiliary probe registering `ionic_%d`, `ibv_devinfo` showing RoCE Ethernet port attributes, sysfs `hw_rev`/`hca_type` readable, netdev up/down reflected in port state, and clean remove without nonempty QP/CQ xarray warnings.
