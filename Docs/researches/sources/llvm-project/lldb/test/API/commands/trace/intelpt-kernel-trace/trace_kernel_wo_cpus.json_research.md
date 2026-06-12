# Research: sources/llvm-project/lldb/test/API/commands/trace/intelpt-kernel-trace/trace_kernel_wo_cpus.json

## Purpose
Intel PT trace description fixture used by trace load, dump, export, or schema tests to validate JSON parsing and trace session reconstruction.

## Important APIs/Data Structures
The fixture is data-oriented rather than callable code. Top-level object keys: cpuInfo, processes, tscPerfZeroConversion, kernel, type. Important fields include cpuInfo, family, file, kernel, loadAddress, model, processes, stepping, timeMult, timeShift.
- LLDB command anchors: `cpuInfo`.

## Control Flow
LLDB trace tests pass this file to `trace load` or related helpers; the loader validates schema fields, creates trace/process/thread/module objects, and later dump commands consume the reconstructed session.

## Dependencies
intel-pt, processes, modules, cpuInfo, tscPerfZeroConversion, loadAddress, kernel.

## Integration Points
Consumed by trace command tests in the same `commands/trace` area, especially load/dump/export tests that need canned Intel PT session descriptions.

## Risks
- Schema drift in trace JSON keys, required fields, or CPU/module representations can invalidate the fixture.
- This appears to be a negative fixture; making it valid may remove diagnostic coverage.

## Test and Build Signals
- Validated indirectly when trace load/dump/export tests accept the fixture or produce expected errors.
