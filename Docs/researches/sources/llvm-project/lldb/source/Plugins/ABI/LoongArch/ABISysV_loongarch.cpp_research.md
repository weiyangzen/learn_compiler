# Research: sources/llvm-project/lldb/source/Plugins/ABI/LoongArch/ABISysV_loongarch.cpp

## Purpose
Implements LLDB's SysV ABI plugin for LoongArch32 and LoongArch64 targets. It defines register metadata, call setup, simple return-value handling, unwind plans, volatility rules, register alias augmentation, and plugin registration.

## Important APIs/data structures
The file defines a DWARF register enum and a 33-entry `std::array<RegisterInfo>` mapping `r1`/`ra`, `r3`/`sp`, `r4`-`r11` argument registers, `r22`/`fp`, and `pc` to generic LLDB roles. `ABISysV_loongarch` uses `m_is_la64` to distinguish register sizes. Key helpers include `UpdateRegister`, `LogInitInfo`, `SetSizedInteger`, `SetSizedFloat`, `GetValObjFromIntRegs`, `GetValObjFromFPRegs`, `GetGenericNum`, and `AugmentRegisterInfo`.

## Control flow
`CreateInstance` accepts `loongarch32` and `loongarch64`, creates the ABI, and records LA64 state. `PrepareTrivialCall` logs inputs, rejects more than eight arguments, writes arguments to `a0` through `a7`, then writes PC, SP, and RA. `SetReturnValueObject` accepts integer/enumeration/pointer values, writes up to two argument registers, and sign-extends 32-bit values on LA64. Return extraction reads integer/pointer values from `a0`/`a1` depending on architecture, reads floating returns from `f0`, and supports 128-bit integer-like values on LA64 through two registers. Unwind plans cover function-entry RA and a frame-pointer fallback.

## Dependencies
The implementation depends on LLVM string utilities, IR type declarations, math helpers, LLDB LoongArch DWARF register definitions, plugin manager, value, register, stack-frame, thread, logging, register value, and value-object APIs. It also reads target architecture flags to determine hardware floating-point callee-save behavior.

## Integration points
The plugin registers as `sysv-loongarch` and is built by `lldbPluginABILoongArch`. `AugmentRegisterInfo` adds ABI aliases such as `a0`, `ra`, `sp`, `fp`, and saved-register names to dynamic register information, allowing generic LLDB code to find argument and frame registers.

## Risks
`GetArgumentValues` is unimplemented. Return handling is limited to simple integer, pointer, and real floating-point types; complex aggregates are not decoded. Callee-save detection includes a string case `"31"` that appears intended to be `"r31"`, which may miss one hardware-name register.

## Test/build signals
Build coverage comes from `lldbPluginABILoongArch`. Runtime signals include ABI selection for both LoongArch32 and LoongArch64, expression calls with up to eight register arguments, LA64 sign-extension of 32-bit returns, float returns from `f0`, register alias augmentation, and frame-pointer fallback unwinding.
