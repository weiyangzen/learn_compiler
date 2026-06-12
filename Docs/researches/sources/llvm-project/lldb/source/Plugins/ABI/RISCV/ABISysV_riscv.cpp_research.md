# Research: sources/llvm-project/lldb/source/Plugins/ABI/RISCV/ABISysV_riscv.cpp

## Purpose
Implements LLDB's RISC-V System V ABI plugin for both RV32 and RV64. It defines ABI register mappings, call setup paths, return-value extraction and setting, unwind fallbacks, register preservation rules, and dynamic register-info augmentation.

## Important APIs/data structures
- `g_register_infos` in the local DWARF namespace provides register metadata for PC and integer registers.
- `g_regs_for_args_count` is 8 for `a0`-`a7`.
- `CreateInstance` accepts `riscv32` and `riscv64`, setting `m_is_rv64`.
- Two `PrepareTrivialCall` overloads support simple address arguments and `ABI::CallArgument` values with LLVM IR prototypes.
- Helpers `AugmentArgSize`, `TotalArgsSizeInWords`, `UpdateRegister`, `GetValObjFromIntRegs`, and `GetValObjFromFPRegs` drive call/return mechanics.
- `AugmentRegisterInfo` adds aliases and generic register numbers to dynamic register descriptions.

## Control flow
The simple call path rejects more than eight arguments, writes them to `a0`-`a7`, then writes PC, SP, and RA. The LLVM IR call path copies host data arguments to target stack memory, replaces host values with target pointers, places arguments into registers and stack slots according to word size, then updates PC, RA, and SP.

`SetReturnValueObject` supports only integer/enumeration/pointer returns up to two ABI registers. `GetReturnValueObjectSimple` extracts integers and pointers from `a0`/`a1`, floating-point values from `fa0` when the hardware FP ABI allows it, or from integer registers for soft-float. The LLVM `Type` overload handles integer, void-as-pointer, and float primitive returns.

Unwind entry rows define CFA as SP and previous PC in RA. Default unwind assumes frame-pointer-based layout with caller FP and return PC stored below CFA.

## Dependencies
Uses LLDB plugin, register, thread, value-object, logging, and process APIs; LLVM `Triple`, `DerivedTypes`, arrays, and limits; and `Utility/RISCV_DWARF_Registers.h` for register numbers. It depends on `ArchSpec` RISC-V flags for RVC, RVE, and floating ABI behavior.

## Integration points
Registered as `sysv-riscv`, built into `lldbPluginABIRISCV`, and used through `RegInfoBasedABI`. Dynamic register augmentation connects ABI names like `ra`, `sp`, `fp`, and `a0`-`a7` to LLDB generic registers.

## Risks
`GetArgumentValues` is unimplemented. The IR call path has subtle stack/register accounting and mutates `CallArgument::value` through `const_cast`. Floating returns for quad precision are explicitly not fully implemented. Code-address validity depends on RVC flags, so incorrect arch flags can reject or allow bad PCs. Return support for aggregates is absent.

## Test/build signals
Build signal is successful `lldbPluginABIRISCV` compilation/linkage. Runtime tests should cover RV32/RV64 creation, simple calls with 0-8 args, IR calls with host data and stack arguments, soft/single/double FP returns, two-register integer returns, CFA validation for RVE vs non-RVE, RVC-aware PC validation, and dynamic register generic mappings.
