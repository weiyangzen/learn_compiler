# Research: sources/llvm-project/lldb/source/Plugins/ABI/SystemZ/ABISysV_s390x.cpp

## Purpose
Implements LLDB's System z s390x System V ABI plugin. It defines register metadata, call setup, argument reading, return-value handling, unwind fallback behavior, and callee-save/volatile register policy for `systemz` targets.

## Important APIs/data structures
- `LLDB_PLUGIN_DEFINE(ABISysV_s390x)` defines the plugin.
- `g_register_infos` maps s390x general, floating-point, and PSW registers to DWARF/generic register kinds.
- `CreateInstance` accepts `llvm::Triple::systemz`.
- `PrepareTrivialCall` handles five register arguments plus stack arguments and a 160-byte call frame.
- `GetFallbackRegisterLocation` marks volatile registers undefined during unwind fallback.

## Control flow
Initialization registers `sysv-s390x`. `PrepareTrivialCall` optionally reserves stack space for arguments beyond the first five, then subtracts 160 bytes for the frame. It writes the first five arguments to generic argument registers, writes remaining arguments to stack as pointers, sets `r14` as return address, updates `r15`/SP, and writes PC.

`GetArgumentValues` reads integer/enumeration/pointer arguments from five registers first, then from stack starting at `sp + 160`; stack reads account for right-justified smaller integer values. `SetReturnValueObject` writes integer/pointer returns to `r2` and floating returns up to 64 bits to `f0`. `GetReturnValueObjectSimple` reads scalar integer returns from `r2`, floats from `f0`, and pointers from `r2`; aggregate returns are treated as memory via address in `r2`.

Entry unwind CFA is `r15 + 160`, with previous PC in `r14`. There is no default unwind plan; `.eh_frame` is expected.

## Dependencies
Uses LLDB plugin, process, register, target, value-object, data extraction, status, logging, and unwind APIs. LLVM `Triple` gates architecture selection and `STLExtras` sizes the register table.

## Integration points
Registered with `PluginManager`, built into `lldbPluginABISystemZ`, and consumed via `RegInfoBasedABI`. It integrates with DWARF register numbers for unwind and generic LLDB register numbers for call and argument handling.

## Risks
No default unwind plan is provided, so unwinding depends heavily on compiler CFI except at function entry. Aggregate return handling guesses that `r2` still holds return storage. Long double and complex returns are not supported. Stack argument right-justification is ABI-specific and easy to regress.

## Test/build signals
Build signal is successful `lldbPluginABISystemZ` linkage. Runtime tests should cover calls with up to and beyond five arguments, integer/pointer/floating returns, aggregate memory returns, volatile fallback unwind behavior, entry unwind CFA `r15 + 160`, and code-address 2-byte alignment.
