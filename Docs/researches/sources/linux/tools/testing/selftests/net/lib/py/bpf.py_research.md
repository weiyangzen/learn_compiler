# Research: sources/linux/tools/testing/selftests/net/lib/py/bpf.py

## Purpose
`bpf.py` provides small Python helpers for interacting with BPF maps and programs through `bpftool`, mainly for XDP-oriented networking selftests.

## Important APIs/Data Structures
- `_format_hex_bytes(value)` converts a signed 32-bit integer into little-endian hex byte tokens accepted by `bpftool`.
- `bpf_map_set(map_name, key, value)` updates a named BPF map entry.
- `bpf_map_dump(map_id)` returns an array map dump as a key/value dictionary.
- `bpf_prog_map_ids(prog_id)` maps BPF map names to IDs for a loaded program.

## Control Flow
The helpers format arguments, call `utils.bpftool`, and optionally parse JSON returned by bpftool. `bpf_prog_map_ids` queries a program, iterates over its map IDs, queries each map, and builds a name-to-ID mapping.

## Dependencies
It depends on `bpftool`, JSON output support in bpftool, and `lib.py.utils.bpftool`. It assumes map entries expose `formatted.key` and `formatted.value` fields.

## Integration Points
The module is re-exported by `lib/py/__init__.py`. It pairs with BPF objects such as `xdp_native.bpf.c` and `xdp_metadata.bpf.c`, whose maps can be configured and inspected from Python tests.

## Risks
`_format_hex_bytes` uses signed four-byte conversion, so values outside signed 32-bit range will fail. JSON schema changes in bpftool would break parsing. Name-based map updates require unique and pinned/visible map names.

## Test/Build Signals
Runtime success is a zero-returning `bpftool` invocation and parsed JSON dictionaries. Failures surface as `CmdExitFailure` from the command wrapper.
