# Research: sources/linux/tools/bpf/bpftool/netlink_dumper.h

## Purpose
`netlink_dumper.h` defines formatting macros used by the bpftool network dumpers. It centralizes the split between JSON output and human-readable plain output for network attachment records.

## Important APIs/Data Structures
The main API is the family of `NET_*` macros: object start/end, nested object start/end, array start/end, string fields, unsigned integer fields, and anonymous scalar output. They rely on bpftool globals `json_output`, `json_wtr`, and `stdout`.

## Control Flow
Each macro emits JSON writer calls when `json_output` is true and otherwise prints the corresponding plain-text fragment. Callers compose the macros in a strict order to build records and arrays.

## Dependencies
The header assumes inclusion in bpftool C files that have access to `jsonw_*` functions and the global JSON state declared by bpftool infrastructure. It also assumes `fprintf()` is available from standard I/O.

## Integration Points
`net.c` and `netlink_dumper.c` use this header to keep XDP, TC, TCX, netkit, flow dissector, and netfilter sections formatted consistently.

## Risks
Because these are macros, they are sensitive to missing semicolons, side effects in arguments, and caller ordering. JSON correctness depends on balanced start/end macro calls. Plain output strings are passed in by callers, so inconsistencies can still be introduced at call sites.

## Test/Build Signals
Compile failures surface quickly if a caller lacks JSON writer declarations. Runtime validation should compare `bpftool -j net show` with non-JSON output for balanced arrays/objects and no trailing malformed text.
