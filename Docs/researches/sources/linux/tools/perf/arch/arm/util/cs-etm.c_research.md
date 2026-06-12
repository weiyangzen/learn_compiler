# Research: sources/linux/tools/perf/arch/arm/util/cs-etm.c

## Purpose
Implements Arm CoreSight ETM/ETE AUX trace recording setup for perf, including event validation, buffer sizing, sink selection, metadata synthesis, snapshot control, and recorder registration.

## Important APIs/Data Structures
- `struct cs_etm_recording` embeds `struct auxtrace_record` with PMU, evlist, and snapshot state.
- Metadata path arrays describe ETMv3, ETMv4, and ETE sysfs read-only registers.
- `enum cs_etm_version` classifies per-CPU trace hardware.
- Major helpers validate context IDs/timestamps, parse snapshot options, set sink attributes, configure recording options, synthesize ETM config registers, compute/fill metadata, and manage snapshot enable/disable.
- `cs_etm_record_init()` allocates and returns the auxtrace record callbacks.

## Control Flow
Recorder initialization finds the CoreSight ETM PMU and installs callbacks. During recording options setup, it ensures only one ETM event, sets AUX mmap requirements, rejects incompatible clockid use, computes snapshot/AUX buffer sizes, moves the ETM event to the front, enables CPU/time/context tracking as needed, adds a dummy tracking event, and validates requested options on relevant online CPUs. Metadata callbacks later count ETM versions and fill AUXTRACE info records per CPU.

## Dependencies
Depends on perf PMU, evlist/evsel, record options, CPU maps, auxtrace/session APIs, CoreSight PMU UAPI constants, sysfs PMU files, page size, and Linux bit helpers.

## Integration Points
Called from ARM `auxtrace_record__init()` for CoreSight events. Generated metadata is consumed by perf data readers and OpenCSD-based decoding when CoreSight support is built.

## Risks
Hardware/sysfs variability is high: missing per-CPU files, old kernels without `ts_source`, unsupported context/timestamp options, and sink lookup failures all affect behavior. Buffer sizing differs for privileged and unprivileged users. Metadata must stay compatible with decoder expectations.

## Test/Build Signals
Errors mention missing CoreSight CPU support, unsupported contextid/timestamp, sink lookup failures, clockid rejection, or invalid snapshot sizing. Successful recordings emit `PERF_AUXTRACE_CS_ETM` metadata with per-CPU ETM/ETE blocks.
