# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_fid.c

## Purpose
This file implements Spectrum FID management. FIDs represent forwarding domains for 802.1Q VLANs, 802.1D bridges, router FIDs, and a dummy FID. The file handles FID allocation, reference counting, hardware programming, VID/port mappings, RIF binding, VNI/NVE association, flooding table setup, and per-port virtual/VLAN mode transitions.

## Important APIs and Data Structures
`struct mlxsw_sp_fid_core` owns the FID rhashtable, VNI rhashtable, family table, and per-port count of port-VID-to-FID mappings. `struct mlxsw_sp_fid` is the common object with refcount, FID index/offset, family pointer, optional RIF, VNI/NVE fields, and ordered port/VID mappings. `struct mlxsw_sp_fid_8021q` and `struct mlxsw_sp_fid_8021d` extend it with VID and bridge ifindex.

`struct mlxsw_sp_fid_family` describes a FID type: index range, object size, flood profile, RIF type, ops, bridge type, PGT base, and SMPE behavior. `struct mlxsw_sp_fid_ops` provides family-specific setup/configure/deconfigure, index allocation, comparison, port/VID map/unmap, VNI and NVE flood operations, flood table setup, PGT sizing, MID lookup, and SFMR packing.

Public APIs include lookup/get/put for FIDs, `mlxsw_sp_fid_vni_set/clear()`, NVE flood index set/clear, RIF set/unset, flood membership set, port/VID map/unmap, per-port FID init/fini, LAG join/leave helpers, and generation-specific core ops `mlxsw_sp1_fid_core_ops` and `mlxsw_sp2_fid_core_ops`.

## Control Flow
FID core init allocates `fid_core`, initializes the FID and VNI rhashtables, allocates per-port mapping counts, and registers each family from the generation/flood-mode family array. Family registration duplicates the static template, allocates the FID bitmap, initializes flood tables and PGT ranges if needed, then stores the family pointer.

`mlxsw_sp_fid_get()` first searches the family list using the family compare op. If absent, it allocates the family-specific object, allocates a FID index, sets up object fields, programs hardware through the family configure op, inserts into the FID rhashtable, adds it to the family list, and starts the refcount. `mlxsw_sp_fid_put()` removes the object once the refcount reaches zero, deprograms hardware, clears the bitmap, warns if port/VID mappings remain, and frees memory.

VNI set inserts the FID into the VNI rhashtable before calling the family VNI operation; failure removes the rhashtable entry and clears validity. RIF set updates FID-to-RIF and VID/VNI-to-FID mappings and handles rollback. Port/VID map flows update local mapping lists, switch ports into virtual mode when needed, program SVFA entries, and update RIF annotations for routed FIDs. Flood setup allocates PGT ranges and programs either controlled flood tables or CFF flood profiles depending on generation and configured flood mode.

## Dependencies
The file depends on Linux rhashtable, refcount, VLAN/bridge/netdevice helpers, and RTNL expectations. It uses `spectrum.h` for FID/RIF/port types, `spectrum_router.h` for RIF access and indexes, and `reg.h` for SFMR, SVFA, SFGC, SFFP, SFMR CFF fields, and related register packing. It also integrates with PGT helpers for flood replication entries.

## Integration Points
Switchdev bridge and VLAN paths acquire 802.1Q/802.1D FIDs and map ports and VIDs. Router code binds RIFs to FIDs and queries FID RIF type. NVE/VXLAN code sets VNI and tunnel flood indexes and clears FDB offload state. Port lifecycle calls per-port FID init/fini, and LAG membership changes initialize or clean up RFID per-port state. Device init selects Spectrum-1 or Spectrum-2 FID core ops; Spectrum-2 further selects controlled or CFF flood mode.

## Risks
This file has many multi-step hardware transactions with software state updates, so rollback paths are critical. Port virtual-mode transitions depend on accurate `port_fid_mappings` counts; leaks or double-unmaps can leave a port in the wrong mode. VNI rhashtable uniqueness depends only on VNI keying, so caller policy must avoid invalid cross-type reuse. Flood-profile IDs are hardware-resource dependent and validated only during init.

The provided source snapshot includes suspicious duplicated initializer fields, such as a repeated `.ops` assignment in the controlled RFID family. Given the file size and complexity, compile coverage is essential before treating this snapshot as clean.

## Test and Build Signals
Build should catch duplicate initializers and missing generation-specific helpers. Runtime signals include bridge/VLAN creation and deletion producing expected FID allocation/refcount behavior, port VID map/unmap returning ports to VLAN mode, RIF attach/detach updating routing behavior, VXLAN VNI lookup working through the VNI hash, flooding membership changes reaching PGT state, and teardown warning-free with empty FID lists and mappings.
