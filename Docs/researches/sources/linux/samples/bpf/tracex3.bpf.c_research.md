# Research: sources/linux/samples/bpf/tracex3.bpf.c

## Purpose
- Block I/O latency histogram BPF sample that records request start times and buckets completion latency by log2 slot.

## Important APIs/Data Structures
- `struct start_key` identifies a block request/device start entry.
- `start` map stores start timestamps for block I/O requests.
- `latency` map stores histogram slots up to `SLOTS`.
- `bpf_prog1()` on `tracepoint/block/block_io_start` records start time; `bpf_prog2()` on `block_io_done` computes delta and increments a bucket.
- `log2l()` converts latency to a histogram slot.

## Control Flow
- Start tracepoints insert timestamp entries keyed by request information.
- Done tracepoints look up and delete the start entry, compute elapsed time, clamp bucket index, and increment the histogram.
- Missing start entries are ignored.

## Dependencies
- Depends on block tracepoint formats, BPF hash/array maps, and `bpf_ktime_get_ns()`.
- Requires the user program to read and clear the `latency` map.

## Integration Points
- Loaded by `tracex3_user.c`, which prints a text histogram and clears counters.
- The tracepoint section names are stable attach points for block I/O events.

## Risks
- Tracepoint field changes or request-key mismatch can lead to missing completions.
- Histogram bucketing is approximate and loses per-request detail.

## Test/Build Signals
- Runtime signal is non-zero histogram buckets under block I/O load.
- Build signal is successful BPF object compilation against tracepoint context definitions.
