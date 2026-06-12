# Research: sources/llvm-project/lldb/test/API/commands/trace/intelpt-multi-core-trace/trace_missing_threads.json

## Purpose
Intel PT trace description fixture used by trace load, dump, export, or schema tests to validate JSON parsing and trace session reconstruction.

## Important APIs/Data Structures
The fixture is data-oriented rather than callable code. Top-level object keys: cpus, cpuInfo, processes, tscPerfZeroConversion, type. Important fields include contextSwitchTrace, cpuInfo, cpus, family, file, id, iptTrace, loadAddress, model, modules.
- LLDB command anchors: `cpus`, `contextSwitchTrace`, `cores/45.perf_context_switch_trace`, `cores/45.intelpt_trace`, `cores/51.perf_context_switch_trace`, `cores/51.intelpt_trace`, `cpuInfo`.

## Control Flow
LLDB trace tests pass this file to `trace load` or related helpers; the loader validates schema fields, creates trace/process/thread/module objects, and later dump commands consume the reconstructed session.

## Dependencies
intel-pt, iptTrace, processes, threads, modules, cpuInfo, cpus, tscPerfZeroConversion, loadAddress.

## Integration Points
Consumed by trace command tests in the same `commands/trace` area, especially load/dump/export tests that need canned Intel PT session descriptions.

## Risks
- Schema drift in trace JSON keys, required fields, or CPU/module representations can invalidate the fixture.
- This appears to be a negative fixture; making it valid may remove diagnostic coverage.

## Test and Build Signals
- Validated indirectly when trace load/dump/export tests accept the fixture or produce expected errors.
