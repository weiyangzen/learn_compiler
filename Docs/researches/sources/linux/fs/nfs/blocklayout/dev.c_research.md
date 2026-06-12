# Research: sources/linux/fs/nfs/blocklayout/dev.c

## Purpose
`dev.c` turns pNFS block-layout device information returned by the server into an in-kernel `pnfs_block_dev` tree. It decodes XDR volume descriptions, resolves or opens the underlying block devices, wires mapping callbacks for simple/sliced/concatenated/striped layouts, and manages SCSI persistent-reservation registration for devices that require fencing.

## Important APIs/Data Structures
- `bl_alloc_deviceid_node()` is the exported allocator for a block-layout `nfs4_deviceid_node`; it decodes a `pnfs_device` payload into `pnfs_block_volume` records, parses the top-level volume, initializes the deviceid node, and marks it unavailable on parse failure.
- `bl_free_deviceid_node()` recursively frees parsed device trees, drops block-device file references, unregisters persistent reservations, and releases the wrapper with RCU.
- `bl_register_dev()` recursively registers SCSI persistent-reservation keys on leaf SCSI devices.
- `struct pnfs_block_dev` holds parsed tree nodes, child arrays, block-device file handles, length/start/disk offsets, PR key, type, and a `map` callback.
- `struct pnfs_block_volume` is the temporary decoded XDR representation for simple, slice, concat, stripe, and SCSI volume forms.
- Mapping callbacks `bl_map_simple()`, `bl_map_concat()`, and `bl_map_stripe()` fill `struct pnfs_block_dev_map` for logical-to-device translation.

## Control Flow
1. `bl_alloc_deviceid_node()` allocates a scratch folio, initializes an XDR stream from `pdev->pages`, reads the volume count, and decodes each volume with `nfs4_block_decode_volume()`.
2. The last decoded volume is treated as the top-level volume and parsed through `bl_parse_deviceid()`.
3. `bl_parse_deviceid()` dispatches by volume type. Simple volumes call `bl_resolve_deviceid()` and open a device by `dev_t`; SCSI volumes validate a designator, try `/dev/disk/by-id/` paths, and require reservation ops; slice/concat/stripe recursively parse children and assign composed mapping behavior.
4. I/O mapping later calls the stored `map` callback. Concats select a child by range, stripes calculate chunk and disk chunk, and simple leaves return their block device and offsets.
5. Device teardown enters through `bl_free_deviceid_node()`, unregisters PR keys, recurses through children, drops `bdev_file`, and frees memory under RCU.

## Dependencies
- Kernel block APIs: `bdev_file_open_by_dev()`, `bdev_file_open_by_path()`, `file_bdev()`, `bdev_nr_bytes()`, and persistent-reservation `pr_ops`.
- SUNRPC/XDR helpers: `xdr_init_decode_pages()`, `xdr_inline_decode()`, `xdr_decode_hyper()`, and scratch folio support.
- pNFS block-layout definitions from `blocklayout.h`, including volume constants, maximum signature/device limits, and layout structs.
- `bl_resolve_deviceid()` from `rpc_pipefs.c` for userspace-assisted simple-volume resolution.
- Deviceid lifecycle helpers such as `nfs4_init_deviceid_node()` and `nfs4_mark_deviceid_unavailable()`.

## Integration Points
- Called by the pNFS deviceid cache when the NFS client receives block-layout device information.
- Supplies map functions used by the block layout driver to translate layout extents to real block devices.
- Uses rpc_pipefs/userspace for simple volume signature resolution and `/dev/disk/by-id` naming for SCSI device discovery.
- Integrates with tracing through `nfs4trace.h` for persistent-reservation registration/unregistration outcomes.

## Risks
- XDR length validation is strict in many places, but the decoded volume count is trusted for allocation size; malformed or huge counts depend on allocator failure rather than an explicit cap.
- Recursive parse failure after children are partially created relies on later device-tree cleanup by the caller; paths returning directly from child parse loops do not locally unwind child state.
- `bl_map_concat()` and `bl_map_stripe()` assume child mapping callbacks succeed; they ignore a false return from `child->map()` and may propagate incomplete maps if invariants break.
- SCSI path probing is distribution-specific and depends on udev naming. Missing multipath naming or unsupported designator types make the device unavailable.
- Persistent-reservation registration must be balanced with teardown; leaks or double unregisters would affect shared storage fencing.

## Test/Build Signals
- Build coverage requires the pNFS block-layout code and block/SCSI persistent-reservation APIs enabled.
- Useful runtime signals include `trace_bl_pr_key_reg`, `trace_bl_pr_key_reg_err`, `trace_bl_pr_key_unreg`, and warnings such as `pNFS: no device found for volume`.
- Exercise cases should include simple device resolution through rpc_pipefs, SCSI by-id lookup, concat/stripe logical mapping, invalid XDR volume data, and unavailable PR ops.
