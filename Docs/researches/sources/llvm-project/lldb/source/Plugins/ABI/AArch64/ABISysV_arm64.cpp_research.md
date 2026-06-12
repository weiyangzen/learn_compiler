# Research: sources/llvm-project/lldb/source/Plugins/ABI/AArch64/ABISysV_arm64.cpp

## Purpose
Implements LLDB's non-Apple AArch64 SysV ABI plugin behavior: plugin creation, expression-call setup, argument and return-value handling, register volatility, code/data address canonicalization, and Linux-specific memory permission overlay support.

## Important APIs/data structures
The central class is `ABISysV_arm64`, derived from the AArch64 ABI base declared in the paired header. Important methods include `CreateInstance`, `PrepareTrivialCall`, `GetArgumentValues`, `SetReturnValueObject`, `GetReturnValueObjectImpl`, `RegisterIsVolatile`, `FixCodeAddress`, `FixDataAddress`, and `GetMemoryPermissions`. Helper data flows use `RegisterContext`, `RegisterInfo`, `RegisterValue`, `Value`, `CompilerType`, `DataExtractor`, `DataBufferHeap`, `UnwindPlan`, and `Process` address masks.

## Control flow
`CreateInstance` accepts `aarch64` and `aarch64_32` triples when the vendor is not Apple. `PrepareTrivialCall` logs the call, rejects more than eight simple arguments, optionally pushes the return address to Linux Guarded Control Stack registers, writes arguments to `x0` through `x7`, then updates `lr`, `sp`, and `pc`. `GetArgumentValues` reads integer, pointer, and reference arguments from `x0` through `x7`, then from stack memory. Return-value setup writes integer/pointer results to `x0`/`x1` and float/vector results to `v0`; return-value extraction mirrors that register layout and uses a helper for small aggregates. Address fixing lazily reads Linux `code_mask` and `data_mask` registers and applies PAC/TBI masking.

## Dependencies
This file depends on LLDB core value, process, target, thread, register, unwind, status, scalar, and value-object APIs, plus LLVM triple and STL helper utilities. Linux-specific paths depend on register names such as `gcs_features_enabled`, `gcspr_el0`, `code_mask`, `data_mask`, and `por_el0` being exposed by the active register context.

## Integration points
`Initialize` and `Terminate` register the plugin as `SysV-arm64` with `PluginManager`. The implementation is built by the AArch64 ABI plugin library and is selected by LLDB's ABI factory for non-Apple AArch64 processes. Expression evaluation uses `PrepareTrivialCall`; frame/value rendering uses return-value methods; unwinding and stepping use volatility and address-fixing hooks.

## Risks
There are explicit unsupported cases: more than eight trivial-call arguments, complex floating returns, large integer returns beyond 128 bits, some aggregate stack-return reconstruction, and FP/SIMD argument extraction. Linux feature register handling is fragile if server-side register exposure differs. The aggregate helper contains a suspicious `if (byte_size || *byte_size == 0)` condition that appears intended to reject missing or zero byte sizes but would reject present sizes.

## Test/build signals
Build coverage comes from `lldbPluginABIAArch64` including this source. Useful test signals include expression calls with eight register arguments, Linux AArch64 calls with and without GCS registers, scalar/float/vector return-value inspection, PAC/TBI address canonicalization, and permission-key memory reads when `por_el0` is available.
