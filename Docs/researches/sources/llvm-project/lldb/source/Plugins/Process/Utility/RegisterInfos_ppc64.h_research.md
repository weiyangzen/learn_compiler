# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_ppc64.h

## Purpose
This header generates the big-endian PPC64 `RegisterInfo` table used by LLDB register contexts. It is guarded by `DECLARE_REGISTER_INFOS_PPC64_STRUCT`, making it a textual include that assumes the includer has established the surrounding LLDB register context environment.

## Important APIs/data structures
The file defines `g_register_infos_ppc64[]` through a `PPC64_REGS` macro. Supporting macros calculate offsets into `GPR_PPC64`, `FPR_PPC64`, `VMX_PPC64`, and `VSX_PPC64` blocks. Register entries cover GPRs, scalar FPRs and `fpscr`, VMX vector registers and status/save registers, and VSX registers. It imports `Utility/PPC64_DWARF_Registers.h` and `lldb-ppc64-register-enums.h`.

## Control flow
All behavior is compile-time macro expansion. The include computes byte offsets by concatenating register-bank struct sizes, emits the `RegisterInfo` array, and checks the final count against `k_num_registers_ppc64`.

## Dependencies
The table depends on PPC64 DWARF constants in the `ppc64_dwarf` namespace, LLDB register enum constants from `lldb-ppc64-register-enums.h`, and storage struct definitions visible to the includer. It also requires LLDB encodings/formats and `LLDB_INVALID_REGNUM`.

## Integration points
Register contexts use the table to translate LLDB register numbers into byte offsets in native register buffers. Generic mappings expose `r1` as stack pointer, `r3`-`r10` as arguments, `cr` as flags, `lr` as return address, and `pc` as program counter.

## Risks
The register-bank offset arithmetic must match the platform's native save area. Any enum/table ordering drift breaks LLDB-number lookup. PPC64 VSX and VMX overlap semantics are represented as independent table entries, so higher layers must handle any architectural aliasing expectations.

## Test/build signals
The count `static_assert` is the primary compile-time guard. Meaningful tests should include PPC64 register enumeration, unwinding via `lr` and `pc`, argument inspection, FPR/VMX/VSX register reads, and remote protocol register packet compatibility.
