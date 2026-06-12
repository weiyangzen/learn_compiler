# Research: sources/llvm-project/lldb/source/Plugins/ABI/PowerPC/ABISysV_ppc.cpp

## Purpose
Implements LLDB's 32-bit PowerPC System V ABI plugin. The file supplies register metadata, call setup, argument reading, return-value handling, unwind plans, and callee-save classification for `ppc` targets.

## Important APIs/data structures
- `g_register_infos` provides ABI register metadata and DWARF/generic mappings.
- `CreateInstance` accepts `llvm::Triple::ppc`.
- `PrepareTrivialCall` sets up inferior calls with up to eight register arguments.
- `ReadIntegerArgument` reads integer/pointer arguments from registers first, then stack.
- `GetReturnValueObjectSimple` and `GetReturnValueObjectImpl` extract scalar, pointer, vector, and aggregate returns.
- `CreateFunctionEntryUnwindPlan` and `CreateDefaultUnwindPlan` build DWARF unwind fallback rows.

## Control flow
Initialization registers `sysv-ppc`. `PrepareTrivialCall` writes up to eight arguments into generic argument registers, aligns `sp` to 16 bytes, pushes the return address, writes `r1`/SP, and sets PC to the target function. More than eight arguments are rejected.

`GetArgumentValues` starts stack arguments at `sp + 48`, fills an array of eight generic argument register IDs, and reads integer/enumeration/pointer values into the supplied `ValueList`. Return setting writes integer/pointer values up to 64 bits to `r3`; floating-point setting copies data into a buffer but does not write a floating register in this implementation path. Simple return extraction reads integer/pointer values from `r3`, floats from `f1`, and vectors from `v2`. Aggregate extraction tries small structures up to 128 bits from register data, otherwise treats `r3` as a memory return pointer.

Unwinding uses LR as previous PC at function entry. The default plan dereferences `r1` for CFA and finds LR at CFA plus one pointer.

## Dependencies
Uses LLDB plugin, target, process, register, value-object, data extraction, logging, and unwind APIs, plus LLVM `Triple` and `STLExtras`.

## Integration points
Registered through `PluginManager`, built into `lldbPluginABIPowerPC`, and initialized by `ABIPowerPC.cpp`. It integrates with generic LLDB register numbers for expression calls and DWARF register numbers for unwind plans.

## Risks
Calls with stack-passed arguments are not implemented. The aggregate return code contains suspicious x86-style names such as `rdx` in a PowerPC path, which is a maintenance risk and may indicate unreachable or stale logic. Floating-point return setting appears incomplete. Callee-save detection is string-based and has comments noting several register classes are not fully handled.

## Test/build signals
Build signal is linkage in `lldbPluginABIPowerPC`. Runtime signals should include 0-8 argument calls, rejection of excess arguments, integer/pointer/floating/vector return extraction, aggregate memory returns, LR-based unwinding, and register volatility checks for `r1`, `r2`, `r13-r31`, and named aliases.
