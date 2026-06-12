# Research: sources/linux/samples/bpf/ibumad_kern.c

## Purpose
Counts InfiniBand userspace MAD read/write tracepoint events by management class.

## Important APIs/Data Structures
Defines array maps `read_count` and `write_count` with 256 entries and tracepoint context `struct ib_umad_rw_args`. Programs are `on_ib_umad_read_recv`, `on_ib_umad_read_send`, and `on_ib_umad_write`.

## Control Flow
Each tracepoint extracts `ctx->mgmt_class`, looks up the appropriate map entry, initializes it to zero if missing, then increments the count.

## Dependencies
Depends on ib_umad tracepoint formats, Linux BPF helpers, and array map semantics. Debug printing can be enabled by defining `DEBUG`.

## Integration Points
Loaded by `ibumad_user.c`, which attaches all programs and periodically dumps both maps.

## Risks
The key is declared as `u8` while map key type is `u32`, relying on stack layout/implicit pointer use that is fragile for strict expectations. Tracepoint struct layout must match kernel format.

## Test/Build Signals
Successful object load and tracepoint attachment are required. Runtime counters should increase when ib_umad read/write events occur.
