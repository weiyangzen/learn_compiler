# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPTJSONStructs.cpp

## Purpose
This file implements JSON serialization and parsing for Intel PT trace bundle structures, including validation rules for user-mode, per-CPU, and kernel trace bundles.

## Important APIs/data structures
Important functions are `JSONTraceBundleDescription::GetCpuIds`, `toJSON` and `fromJSON` overloads for `JSONModule`, `JSONThread`, `JSONProcess`, `JSONCpu`, `pt_cpu`, `JSONKernel`, and `JSONTraceBundleDescription`. It maps `pt_cpu.vendor` between libipt enum values and bundle strings.

## Control flow
Serialization builds LLVM JSON objects field by field, omitting optional fields when absent. Parsing uses `llvm::json::ObjectMapper`, then performs cross-field validation: CPU traces require `tscPerfZeroConversion`, kernel bundles require `cpus`, kernel bundles cannot include nonempty `processes`, and non-kernel bundles require `processes`. CPU info is parsed manually because `pt_cpu` is not namespace-local for automatic mapping.

## Dependencies
The file depends on `TraceIntelPTJSONStructs.h`, LLVM JSON support, LLDB remote packet JSON helpers for `JSONUINT64` and TSC conversion, and libipt `pt_cpu`.

## Integration points
The bundle loader consumes `fromJSON` results, the saver writes `toJSON` output, and `TraceIntelPT` uses `GetCpuIds` to initialize base trace CPU data for postmortem traces.

## Risks
The root `type` string is parsed but not validated against `"intel-pt"` here. Numeric narrowing from parsed `uint64_t` to libipt CPU fields and `cpu_id_t` is unchecked. Accessing `cpuInfo` through the raw object assumes the field exists after object mapping, so error context depends on JSON parser behavior.

## Test/build signals
Tests should round-trip complete bundles, reject per-CPU bundles without TSC conversion, reject invalid kernel/process combinations, and verify CPU vendor mapping for `GenuineIntel` and unknown values.
