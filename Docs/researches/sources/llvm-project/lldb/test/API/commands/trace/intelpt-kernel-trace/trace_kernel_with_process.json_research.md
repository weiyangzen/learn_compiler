# Research: sources/llvm-project/lldb/test/API/commands/trace/intelpt-kernel-trace/trace_kernel_with_process.json

## Purpose
Intel PT trace description fixture used by trace load, dump, export, or schema tests to validate JSON parsing and trace session reconstruction.

## Important APIs/Data Structures
The fixture is data-oriented rather than callable code. Top-level object keys: cpus, cpuInfo, processes, tscPerfZeroConversion, type, kernel. Important fields include contextSwitchTrace, cpuInfo, cpus, family, file, id, iptTrace, kernel, loadAddress, model.
- LLDB command anchors: `cpus`, `contextSwitchTrace`, `cpuInfo`.

## Control Flow
LLDB trace tests pass this file to `trace load` or related helpers; the loader validates schema fields, creates trace/process/thread/module objects, and later dump commands consume the reconstructed session.

## Dependencies
intel-pt, iptTrace, processes, threads, modules, cpuInfo, cpus, tscPerfZeroConversion, loadAddress, kernel.

## Integration Points
Consumed by trace command tests in the same `commands/trace` area, especially load/dump/export tests that need canned Intel PT session descriptions.

## Risks
- Schema drift in trace JSON keys, required fields, or CPU/module representations can invalidate the fixture.

## Test and Build Signals
- Validated indirectly when trace load/dump/export tests accept the fixture or produce expected errors.
