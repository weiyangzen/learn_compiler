# Research: sources/linux/drivers/platform/x86/uv_sysfs.c

## Purpose
Creates `/sys/firmware/sgi_uv` topology and platform information for HPE SGI UV systems, including hub objects, hub ports, PCI topology objects, and hubless-system attributes.

## Important APIs/Data Structures
Global state tracks `sgi_uv_kobj`, ksets for hubs and PCI buses, BIOS buffers, UV hub and port wrapper objects, PCI topology objects, cnode mappings, and BIOS heap memory. It defines custom `kobj_type`/`sysfs_ops` structures for hubs, ports, and PCI topology entries, along with base kobject attributes such as partition ID, coherence ID, UV type, arch type, hub type, and hubless state.

## Control Flow
Init exits unless the system is UV or hubless UV. It creates the firmware kobject, handles hubless systems with a small attribute group, or performs BIOS setup, hub enumeration, port enumeration, and PCI topology parsing. Hubs are read from UV BIOS, mapped to cnodes by location, and exposed under `hubs`. Ports become child kobjects. PCI topology text from BIOS is parsed into per-bus kobjects under `pcibuses`. Exit reverses topology creation and frees BIOS heap memory.

## Dependencies
Depends on UV architecture helpers and BIOS calls from `asm/uv/*`, sysfs/kobject APIs, ksets, vmalloc, dynamic allocation helpers, and global UV partition/coherency identifiers.

## Integration Points
Integrates with the firmware sysfs hierarchy through `firmware_kobj`. It consumes UV BIOS topology APIs and exposes data to user space tooling that inspects SGI/HPE UV hardware topology.

## Risks
Manual kobject lifetime and multi-stage error unwinding are complex. PCI topology parsing is string-format dependent and mutates line buffers while constructing object names. BIOS buffer sizing loops and object counts must be trusted carefully. Hubless and full UV paths have different init/exit behavior.

## Test/Build Signals
Build requires UV architecture headers and platform support. Runtime signals include `/sys/firmware/sgi_uv` creation, populated `hubs` and `pcibuses` directories on UV systems, correct hub/port attributes, and clean unload without leaked or dangling kobjects.
