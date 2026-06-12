# Research: sources/linux/drivers/pcmcia/rsrc_nonstatic.c

## Purpose
Implements resource databases and allocation policy for PCMCIA sockets that do not have static memory/IO mappings, including CardBus bridges.

## Important APIs/data structures
Defines `struct resource_map` interval lists and `struct socket_data` containing available, validated-memory, and IO databases. Exports `pccard_nonstatic_ops` with `validate_mem`, `find_io`, `find_mem`, `init`, and `exit` callbacks. Sysfs attributes expose `available_resources_io` and `available_resources_mem`.

## Control flow
Initialization allocates empty circular interval lists and attempts PCI auto-add from parent bridge windows. Admin writes add or remove managed IO/memory intervals. IO allocation searches available intervals with alignment constraints and can extend existing windows. Memory allocation prefers validated memory, falls back to unvalidated memory, and handles low/high placement depending on socket features. Optional probing validates regions using CIS readability or checksum fallback.

## Dependencies
Depends on Linux resource APIs, PCI helpers, IO port probing, ioremap, PCMCIA socket internals, and optional `CONFIG_PCMCIA_PROBE`.

## Integration points
Yenta CardBus sockets use these operations. The sysfs class interface adds resource database files only for sockets whose `resource_ops` pointer is `pccard_nonstatic_ops`.

## Risks
Resource probing can touch IO ports or memory windows with platform-specific side effects, hence safeguards around root buses and legacy x86 ports. Interval manipulation must preserve sorted circular lists. Memory validation temporarily drops `ops_mutex` around CIS validation callbacks.

## Test/build signals
Builds as part of PCMCIA resource management. Runtime signals include sysfs resource files, parent PCI bridge window logs, successful `available_resources_setup_done`, and card CIS/resource allocation success without probe warnings.
