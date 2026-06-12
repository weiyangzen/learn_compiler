# Research: sources/linux/samples/bpf/xdp_sample.bpf.h

## Purpose
- BPF-side helper header for XDP samples, defining common errno/action constants, MAC swap helper, alias-safe READ/WRITE_ONCE primitives, and no-tear counter update macros.

## Important APIs/Data Structures
- `rec_i` is an index-like record type used for map/stat addressing.
- Action/error enum values define shared statistic indexes beyond raw XDP actions.
- `swap_src_dst_mac()` swaps Ethernet source and destination addresses in packet data.
- `READ_ONCE()`, `WRITE_ONCE()`, `NO_TEAR_ADD()`, and `NO_TEAR_INC()` implement verifier-friendly counter updates.
- `ARRAY_SIZE()` is available to BPF C sources using the header.

## Control Flow
- The header has no runtime entry point; it is expanded into BPF programs that need shared XDP sample helpers.
- Read/write-once helpers switch on object size to perform alias-safe volatile accesses.

## Dependencies
- Depends on BPF C compilation, Ethernet header layout, and shared type definitions included by consumer files.
- Used together with `xdp_sample_shared.h` for `struct datarec` counters.

## Integration Points
- Included by `xdp_sample.bpf.c` and XDP sample programs needing common stats helpers.
- Keeps BPF-side constants aligned with user-space stats interpretation.

## Risks
- Counter macros are non-atomic per record and rely on per-CPU or otherwise safe update contexts.
- Changing enum/index values without updating user-space printing breaks stats labeling.

## Test/Build Signals
- Build signal is successful inclusion in BPF objects without verifier or compiler aliasing issues.
- Runtime signal is indirect through correctly labeled and incremented XDP sample counters.
