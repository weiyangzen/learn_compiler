# Research: sources/linux/drivers/pcmcia/pcmcia_cis.c

## Purpose
This file provides higher-level CIS helper APIs for PCMCIA client drivers and the bus layer. It wraps raw tuple iteration/parsing, loops over configuration-table entries, fills default I/O and memory resource requests from CIS data, returns raw tuple payloads, and extracts Ethernet MAC addresses from LAN function-extension tuples.

## Important APIs/data structures
- `pccard_read_tuple()` reads and optionally parses one tuple from a socket/function.
- `pcmcia_loop_config()` iterates `CISTPL_CFTABLE_ENTRY` tuples and calls a driver-supplied configuration check.
- `pcmcia_loop_tuple()` iterates raw tuples of a requested code for a `pcmcia_device`.
- `pcmcia_get_tuple()` returns an allocated copy of the first tuple payload for a code.
- `pcmcia_get_mac_from_cis()` extracts `CISTPL_FUNCE_LAN_NODE_ID` into a `struct net_device` when `CONFIG_NET` is enabled.
- Internal structs `pcmcia_cfg_mem`, `pcmcia_loop_mem`, and `pcmcia_loop_get` carry callback state.

## Control flow
`pccard_read_tuple()` allocates a temporary buffer, finds the first desired tuple, copies its data, and dispatches `pcmcia_parse_tuple()`. `pccard_loop_tuple()` generalizes this loop: find the first tuple, get data, optionally parse, call a callback, and continue while the callback returns nonzero. `pcmcia_loop_config()` uses that loop for configuration entries, recording defaults, checking Vcc when requested, setting Vpp/audio flags, filling I/O window resources and line counts, filling one memory window, then invoking the driver's `conf_check()`. `pcmcia_get_tuple()` uses a loop callback that copies the first tuple payload and stops. MAC extraction validates FUNCE type and length before setting the netdev address.

## Dependencies
The file depends on lower-level CIS iterators in `cistpl.c`, parser output types from PCMCIA headers, `struct pcmcia_device` from `pcmcia/ds.h`, network helpers under `CONFIG_NET`, and resource flag conventions used by `pcmcia_resource.c`.

## Integration points
Client drivers use `pcmcia_loop_config()`, `pcmcia_loop_tuple()`, `pcmcia_get_tuple()`, and `pcmcia_get_mac_from_cis()` during probe. `ds.c` uses `pccard_read_tuple()` while querying devices and probing configuration base/register masks. The resource fields populated here are later consumed by `pcmcia_request_io()`, `pcmcia_request_window()`, and `pcmcia_enable_device()`.

## Risks
Configuration auto-fill mutates `p_dev` resource fields while iterating, so driver callbacks must treat them as tentative until they accept a config. The two-window I/O heuristic chooses network versus serial windows based on length for multifunction cards. Vcc/Vpp units are derived from CIS power fields divided by 10000, so parser correctness is critical. The tuple loop treats parse failures as skip-and-continue.

## Test/build signals
Build into the `pcmcia` module. Runtime signals include client drivers successfully finding a valid configuration, correct resource requests after `pcmcia_loop_config()`, MAC addresses populated from CIS for network cards, and robust behavior when malformed tuples are skipped.
