# Research: sources/linux/drivers/xen/xenfs/xenstored.c

## Purpose
Implements xenfs files that expose xenstored bootstrap information to the initial domain.

## Important APIs/data structures
Defines `xsd_kva_file_ops` and `xsd_port_file_ops`. Helpers include `xsd_read`, `xsd_release`, `xsd_kva_open`, `xsd_kva_mmap`, and `xsd_port_open`. The data exposed is `xen_store_interface` as a kernel virtual address/mmap target and `xen_store_evtchn` as an event channel number.

## Control flow
Opening `xsd_kva` formats the Xenstore interface address into `file->private_data`; read returns that string and mmap maps at most one page using `remap_pfn_range`. Opening `xsd_port` formats the event channel as a string. Release frees the formatted private data.

## Dependencies
Depends on Xen page helpers, `xen_store_interface`, `xen_store_evtchn`, `virt_to_pfn`, VMA remapping, and VFS simple read helpers.

## Integration points
These file operations are inserted by `super.c` into xenfs only for the initial domain, allowing userspace xenstored setup to learn or map the shared Xenstore page and port.

## Risks
The mmap path must reject oversized mappings and nonzero offsets. The formatted address has privileged implications, so exposure must stay dom0-only. Private data allocation failure must propagate as `-ENOMEM`.

## Test/build signals
Built through xenfs when `CONFIG_XEN_DOM0` contributes `xenstored.o`. Runtime checks include reading `xsd_kva`/`xsd_port`, mmap size validation, and successful one-page mapping of the Xenstore interface.
