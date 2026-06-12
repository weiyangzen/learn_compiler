# Research: sources/linux/samples/bpf/xdp_sample_shared.h

## Purpose
- Tiny shared header defining the counter record layout used by both BPF and user-space XDP sample statistics code.

## Important APIs/Data Structures
- `struct datarec` contains `processed`, `dropped`, `issue`, `xdp_pass`, `xdp_drop`, `xdp_redirect`, and `info` counters.
- The include guard `_XDP_SAMPLE_SHARED_H` prevents duplicate definitions.

## Control Flow
- There is no executable control flow; the file provides a stable memory layout for maps shared across BPF and user space.

## Dependencies
- Depends only on fixed-width integer types being available in consumers.
- Consumers must agree on alignment and field order.

## Integration Points
- Included by `xdp_sample.bpf.c`, XDP sample BPF programs, and `xdp_sample_user.c`.
- Defines the value ABI for per-CPU stats maps.

## Risks
- Field reordering or type changes would break existing map interpretation between BPF and user space.
- The generic field names require consumers to document what `issue` and `info` mean for each map.

## Test/Build Signals
- Build signal is successful shared compilation in both BPF and user-space contexts.
- Runtime signal is coherent stats values when user space reads BPF maps using this layout.
