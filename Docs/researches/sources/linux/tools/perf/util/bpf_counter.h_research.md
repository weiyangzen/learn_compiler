# Research: sources/linux/tools/perf/util/bpf_counter.h

## Purpose
Declares the common BPF counter interface used by perf event selectors and provides no-op fallbacks when BPF skeleton support is disabled.

## Important APIs/data structures
- `struct bpf_counter_ops` groups `load`, `enable`, `disable`, `read`, `destroy`, and `install_pe` callbacks.
- Function typedefs define the `evsel` and `evsel` plus `target` callback signatures.
- Public APIs are `bpf_counter__load`, `bpf_counter__enable`, `bpf_counter__disable`, `bpf_counter__read`, `bpf_counter__destroy`, `bpf_counter__install_pe`, `bperf_trigger_reading`, and `set_max_rlimit`.

## Control flow
With `HAVE_BPF_SKEL`, the header exposes real functions implemented by BPF counter source files. Without skeleton support, inline stubs make loading/enabling/disabling/installing/destroying harmless and make reads return `-EAGAIN`.

## Dependencies
Forward-declares `struct evsel` and `struct target`; fallback stubs use `linux/err.h` for `EAGAIN`.

## Integration points
Included by counter users, ftrace/off-cpu setup code for `set_max_rlimit`, and BPF counter implementations that publish or consume `struct bpf_counter_ops`.

## Risks
The fallback path silently disables BPF counter behavior, so callers must treat `-EAGAIN` from reads as a signal to use the normal perf path. Callback ownership is external to the header and depends on `evsel->bpf_counter_ops` being managed correctly.

## Test/build signals
Compile-time signal is the `HAVE_BPF_SKEL` define. A non-BPF build should still compile callers through the inline stubs.
