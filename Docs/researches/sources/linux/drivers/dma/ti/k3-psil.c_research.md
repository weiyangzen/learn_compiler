# Research: sources/linux/drivers/dma/ti/k3-psil.c

## Purpose
This file is the runtime PSI-L endpoint configuration lookup library for TI K3 SoCs. It chooses the active SoC’s endpoint map, finds endpoint configuration records by thread ID, and exposes an override helper that rewrites a mapped endpoint configuration based on a consumer’s device-tree DMA reference.

## Important APIs/Data Structures
- `static const struct soc_device_attribute k3_soc_devices[]`: maps SoC family strings to `struct psil_ep_map` instances.
- `static DEFINE_MUTEX(ep_map_mutex)` and `static const struct psil_ep_map *soc_ep_map`: lazy one-time selection of the current SoC map.
- `psil_get_ep_config(u32 thread_id)`: exported lookup routine returning a mutable `struct psil_endpoint_config *` or `ERR_PTR`.
- `psil_set_new_ep_config(struct device *dev, const char *name, struct psil_endpoint_config *ep_config)`: exported helper that finds a DMA phandle by name, resolves its thread ID, looks up the endpoint config, and overwrites it with caller-provided contents.

## Control Flow
- On the first `psil_get_ep_config` call, the function locks the mutex, matches the current machine against `k3_soc_devices`, caches the selected map pointer, unlocks, and then performs the lookup.
- If the requested thread ID is a destination thread and the SoC has an explicit destination map, the function scans that map first.
- If no destination-specific match is found, it clears the destination-offset bit and searches the source map, enabling the symmetric-source fallback described in the private header.
- If no entry exists in either applicable map, the function returns `ERR_PTR(-ENOENT)`.
- `psil_set_new_ep_config` validates the device and OF node, matches the requested `dma-names` string, parses the corresponding `dmas` phandle, extracts the thread ID, looks up the current endpoint configuration, and copies the caller’s replacement config over the stored entry.

## Dependencies
- SoC identification via `soc_device_match` and `struct soc_device_attribute`.
- Device tree parsing helpers `of_property_match_string` and `of_parse_phandle_with_args`.
- SoC-specific endpoint map objects from the `k3-psil-*.c` files.

## Integration Points
- Exported symbols are consumed by the K3 UDMA driver stack and any other component that needs PSI-L endpoint metadata.
- `psil_set_new_ep_config` allows a driver to mutate the static map entry selected by a named DMA specifier, which is a lightweight customization hook layered on top of DT-provided thread IDs.
- The `k3_soc_devices` table is the core integration contract between SoC family naming in `sys_soc` and the endpoint map library.

## Risks
- The returned configuration pointer is mutable shared state inside the selected SoC map; callers can change global behavior for later lookups.
- SoC selection is cached after the first successful match, so the code assumes the running system has one stable family identity.
- Family-name matching must stay aligned with the kernel’s SoC reporting strings; a mismatch yields `-ENOTSUPP` even if the proper map was built.
- `psil_set_new_ep_config` mutates the lookup table in place without cloning, so incorrect overrides affect all users of that thread ID.

## Test/Build Signals
- Build-time signal: exported GPL symbols for `psil_get_ep_config` and `psil_set_new_ep_config`.
- Runtime success indicators: debug log naming the selected map and successful thread lookup for requested DMA phandles.
- Runtime failure indicators: `No compatible machine found for map` and `thread ID ... not defined in map` errors.

