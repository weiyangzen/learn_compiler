# Research: sources/linux/tools/bpf/bpftool/map.c

## Purpose
`map.c` implements `bpftool map`: showing maps, dumping entries, updating/looking up/deleting keys, creating and pinning maps, reading queue/stack-style maps, and freezing maps. It handles raw hex formatting, per-CPU value layout, BTF-aware formatted dumps, map-in-map/program-array values, and JSON/plain output.

## Important APIs/Data Structures
- Map classification helpers: `map_is_per_cpu()`, `map_is_map_of_maps()`, `map_is_map_of_progs()`, and `map_type_from_str()`.
- Entry parsing/formatting helpers: `parse_bytes()`, `parse_elem()`, `fill_per_cpu_value()`, `print_entry_json()`, `print_entry_plain()`, and error-formatting variants.
- Show helpers: `show_map_header_json/plain()` and `show_map_close_json/plain()`.
- Dump helpers: `map_dump()`, `dump_map_elem()`, `maps_have_btf()`, `get_map_kv_btf()`, and `free_map_kv_btf()`.
- Command handlers: `do_show()`, `do_dump()`, `do_update()`, `do_lookup()`, `do_getnext()`, `do_delete()`, `do_pin()`, `do_create()`, `do_pop_dequeue()`, and `do_freeze()`.
- `static struct hashmap *map_table` stores pinned paths keyed by map id during show operations.

## Control Flow
`do_map()` dispatches subcommands. Show/list optionally builds pinned-path and process-reference tables, then either shows explicit map specs or iterates all map ids. Dump resolves one or more read-only fds, decides whether to use BTF formatting, iterates keys with `bpf_map_get_next_key()`, looks up values, prints each entry, and reports element counts. Update/lookup/getnext/delete parse a map spec and byte-oriented key/value clauses, then call the corresponding BPF map syscall wrapper. Create parses map attributes, optional offload device and inner map, raises rlimit if needed, creates the map, and pins it.

## Dependencies
The file depends on libbpf BPF map APIs, BTF and BTF dumper APIs, libbpf map type strings, shared fd/pin/reference helpers from `common.c`, JSON writer APIs, and command globals from `main.h`. It also relies on `get_possible_cpus()` for per-CPU map value sizing.

## Integration Points
`main.c` exposes the top-level `map` command. `map_perf_ring.c` supplies the `event_pipe` command handler declared in `main.h` and referenced in `map.c`'s command table. `iter.c` reuses map fd parsing for iterator map targets. Program-array updates call `prog_parse_fd()` from `common.c`, and map-in-map updates call map fd parsers recursively.

## Risks
Per-CPU values require rounded value strides times possible CPUs; incorrect sizing would corrupt update/dump buffers. `parse_elem()` is recursive and mutates argv, so argument order and duplicate detection are important. BTF formatted output uses a JSON writer even for plain text BTF formatting, which creates a distinct output style from raw plain dumps. Map create requires a nonzero parsed type; any future type value assumptions should be checked. Some operations close fds in helper paths, so double-close risks need attention when modifying loops.

## Test/Build Signals
Runtime coverage should include `map show/list`, `map dump`, `map lookup`, `map update`, `map delete`, `map getnext`, `map create`, `map pin`, `map freeze`, `map pop/dequeue`, and `map event_pipe`. Test both JSON and plain output, maps with and without BTF, per-CPU maps, prog arrays, map-in-map types, read-only fd opens, name/id/pinned specs, and multi-fd dump/show behavior.
