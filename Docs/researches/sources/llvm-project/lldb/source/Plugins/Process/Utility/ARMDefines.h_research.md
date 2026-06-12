# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/ARMDefines.h

## Purpose
`ARMDefines.h` provides common ARM/Thumb ISA definitions used by LLDB process utility code, especially condition-code decoding and CPSR bit/mode masks.

## Important APIs/data structures
Important definitions include `ARM_ShifterType`, condition-code macros `COND_EQ` through `COND_UNCOND`, `ARMCondCodeToString(uint32_t)`, `ARMConditionPassed(uint32_t, uint32_t)`, CPSR bit-position macros, CPSR mode macros, and CPSR mask macros.

## Control flow
`ARMCondCodeToString` maps a condition code to the canonical ARM suffix and treats unknown values as unreachable. `ARMConditionPassed` extracts N/Z/C/V from CPSR and evaluates the supplied condition using ARM condition semantics; unconditional and default cases return true.

## Dependencies
The file depends on LLVM `ErrorHandling` for `llvm_unreachable`, C assertions, and fixed-width integer types.

## Integration points
ARM instruction emulation, stepping, disassembly-related process utilities, or breakpoint analysis code can include this header to evaluate conditional execution and CPSR state.

## Risks
The macros are global within `lldb_private` inclusion context and can collide with other names. `ARMCondCodeToString` will abort on unknown values, so callers must validate condition nibbles. The default true behavior in `ARMConditionPassed` means unexpected condition values are treated as passing.

## Test/build signals
Tests should cover all condition codes against representative CPSR flag combinations, string conversion for known codes, and CPSR mask values used by ARM stepping logic. Build signals are straightforward header-only inclusion across ARM utility users.
