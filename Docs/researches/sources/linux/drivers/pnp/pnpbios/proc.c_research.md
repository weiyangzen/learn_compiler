# Research: sources/linux/drivers/pnp/pnpbios/proc.c

## Purpose
This file implements the optional `/proc/bus/pnp` interface for legacy PNPBIOS services, including device node data, boot/current resource streams, ESCD information, ISA PnP config, and static legacy resources.

## Important APIs/data structures
- `proc_pnp` and `proc_pnp_boot` store proc directory roots.
- Show functions expose `configuration_info`, `escd_info`, `escd`, `legacy_device_resources`, and `devices`.
- `pnpbios_proc_ops` supports reading and writing per-node resource streams.
- Public local APIs are `pnpbios_interface_attach_device()`, `pnpbios_proc_init()`, and `pnpbios_proc_exit()`.

## Control flow
`pnpbios_proc_init()` creates `/proc/bus/pnp`, `/proc/bus/pnp/boot`, and summary files. As devices are inserted, `pnpbios_interface_attach_device()` creates per-node files for current configuration when allowed and boot configuration always. Reading a node fetches it with `pnp_bios_get_dev_node()` and dumps raw node data. Writing validates length, copies userspace data into the node stream, and writes it back with `pnp_bios_set_dev_node()`.

## Dependencies
The file depends on procfs, seq_file, usercopy helpers, PNPBIOS service wrappers, `node_info.max_node_size`, and the current-config policy flag.

## Integration points
`pnpbios/core.c` initializes this interface and attaches nodes during enumeration when `CONFIG_PNPBIOS_PROC_FS` is enabled. External legacy tools can inspect or modify BIOS resource streams through these proc entries.

## Risks
The interface allows direct firmware resource writes without notifying the PNP driver model, matching the Kconfig warning. ESCD and legacy-resource reads allocate up to bounded or fixed-size buffers and rely on BIOS-reported sizes. Per-node writes must match the exact node data length or they are rejected.

## Test/build signals
With procfs enabled, `/proc/bus/pnp` should contain `devices`, `configuration_info`, `escd_info`, `escd`, `legacy_device_resources`, `boot/`, and per-node files. Writes should fail with `-EINVAL` for wrong sizes and should call BIOS set-node only for exact-length buffers.
