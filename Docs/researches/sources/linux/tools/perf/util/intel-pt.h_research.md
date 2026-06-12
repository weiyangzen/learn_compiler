# Research: sources/linux/tools/perf/util/intel-pt.h

## Purpose
Defines the public Intel PT auxtrace interface and AUXTRACE_INFO private-field layout shared between recording code and the decoder.

## Important APIs/Data Structures
The anonymous enum indexes Intel PT metadata fields such as PMU type, time conversion, TSC/MTC/CYC capability bits, sched-switch mode, snapshot/per-CPU flags, max non-turbo ratio, and filter-string length. Public APIs are `intel_pt_recording_init()`, `intel_pt_process_auxtrace_info()`, and `intel_pt_pmu_default_config()` with forward declarations for perf session, tool, PMU, event, and event attributes.

## Control Flow
Recording code uses the enum to write private AUXTRACE_INFO values; processing code reads those fields in `intel_pt_process_auxtrace_info()`. Consumers call recording init while setting up perf record, call PMU default config when preparing attributes, and call auxtrace-info processing when reading perf.data.

## Dependencies
Depends on Linux `types.h` and perf's auxtrace/session/event abstractions via forward declarations. The numeric field order is coupled to `intel-pt.c` and the record-side Intel PT code outside this file.

## Integration Points
This header is the contract between perf record and perf report/inject for Intel PT metadata. Any change to indexes or meaning must be coordinated with AUXTRACE_INFO producers and readers.

## Risks
The highest risk is ABI drift in the enum because perf.data files store values positionally. Adding fields requires backward-size checks like those in `intel_pt_has()`. Incorrect default-config declarations can break Intel PT PMU event setup.

## Test/Build Signals
Compile coverage comes from all Intel PT users including record and report builds. Runtime compatibility is signaled by successful AUXTRACE_INFO parsing for older and newer perf.data files and by correct defaults when recording `intel_pt//` events.
