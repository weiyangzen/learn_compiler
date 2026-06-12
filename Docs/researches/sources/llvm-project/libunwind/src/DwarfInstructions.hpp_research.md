# Research: sources/llvm-project/libunwind/src/DwarfInstructions.hpp

## Purpose

`DwarfInstructions.hpp` maps parsed DWARF call frame information onto concrete libunwind register state. It is the execution layer that takes an FDE/CIE decoded by `CFI_Parser`, computes the canonical frame address, restores saved registers, authenticates or adjusts return addresses for target-specific ABIs, and replaces the current register context with the caller frame.

## Important APIs/Data Structures

- `template <typename A, typename R> class DwarfInstructions`: parameterized by address-space type `A` and register-set type `R`.
- `stepWithDwarf(A&, R::link_hardened_reg_arg_t pc, pint_t fdeStart, R&, bool& isSignalFrame, bool stage2)`: main unwind-step entry point; returns libunwind status codes such as `UNW_STEP_SUCCESS`, `UNW_EBADFRAME`, `UNW_EBADREG`, and AArch64 cross-unwind errors.
- `getCFA(...)`: computes the canonical frame address from `PrologInfo::cfaRegister/cfaRegisterOffset` or `cfaExpression`.
- `getSavedRegister`, `getSavedFloatRegister`, `getSavedVectorRegister`: interpret `CFI_Parser<A>::RegisterLocation` and read saved values from CFA-relative memory, DWARF expressions, or another register.
- `evaluateExpression(...)`: small DWARF expression evaluator used for CFA and register location expressions.
- AArch64 helpers `isReturnAddressSigned` and `isReturnAddressSignedWithPC` inspect `UNW_AARCH64_RA_SIGN_STATE`.
- `getSparcWCookie` overloads retrieve a SPARC64 window-cookie when the register class exposes it.

## Control Flow

`stepWithDwarf` first calls `CFI_Parser<A>::decodeFDE` for `fdeStart`, then runs `CFI_Parser<A>::parseFDEInstructions<R>` up to the supplied PC. If parsing succeeds, it computes the CFA and creates `newRegisters` as a copy of the current register state. The new stack pointer is initialized to the CFA before per-register CFI directives are applied.

The method iterates from DWARF register zero through `R::lastDwarfRegNum()`. For each saved register location, it chooses a float, vector, return-address, or general-register restore path based on the `R` validity predicates and the CIE return-address register. If the return-address register has no explicit location, it falls back to the current register value for leaf functions. It then records whether the frame is a signal frame, performs target-specific return-address handling, sets the new instruction pointer to the restored return address, assigns `registers = newRegisters`, and reports success.

`evaluateExpression` reads a ULEB128 expression length, initializes a fixed local stack with the initial CFA/stack value, and interprets a subset of DWARF stack-machine opcodes. It handles constants, register reads, CFA-relative register forms, dereferences, arithmetic, comparisons, stack manipulation, and simple control flow. Unsupported expression opcodes abort rather than returning an approximate result.

## Dependencies

- Includes `DwarfParser.hpp` for `CFI_Parser`, `CIE_Info`, `FDE_Info`, `PrologInfo`, and register-location kinds.
- Includes `Registers.hpp` for the architecture-specific register-set contract, `v128`, architecture IDs, and DWARF register constants.
- Uses `config.h`, `dwarf2.h`, `libunwind_ext.h`, and libunwind status/register constants.
- Requires address-space APIs such as `get8`, `get16`, `get32`, `get64`, `getP`, `getRegister`, `getDouble`, `getVector`, `getULEB128`, and `getSLEB128`.
- Uses target compile-time macros for AArch64 MTE/PAuth, ARM PAuth, SPARC/SPARC64, and PPC64 TOC restoration.

## Integration Points

- Consumed by the unwind cursor implementation to advance a cursor using DWARF CFI once an FDE has been located.
- Relies on `DwarfParser.hpp` to normalize raw CFI opcodes into `PrologInfo`.
- Relies on `Registers.hpp` classes to expose a uniform register manipulation API across target architectures.
- Feeds `isSignalFrame` back to upper unwind logic so signal-frame rules can be applied outside this file.
- Integrates with architecture ABI details: AArch64 pointer authentication and MTE stack tagging, ARM return authentication code, SPARC call-delay adjustments and register windows, SPARC64 encrypted window restore, and PPC64 TOC register recovery.

## Risks

- Unsupported register locations such as `kRegisterOffsetFromCFA` in restore helpers abort, so new DWARF producer behavior can become a hard failure.
- `evaluateExpression` uses a fixed 100-entry stack and does not explicitly check stack overflow, underflow, or expression bounds beyond the decoded expression end.
- The expression evaluator implements only the opcodes needed by libunwind; unsupported opcodes abort.
- Return-address authentication is highly target-specific. Cross unwinding on AArch64 signed return addresses can fail with `UNW_ECROSSRASIGNING`.
- PPC64 TOC restoration depends on exact instruction encodings at the return address.
- Stage-2 AArch64 MTE retagging uses inline assembly and is only active for native AArch64 builds.

## Test/Build Signals

- Build coverage depends on compiling target-specific libunwind configurations because large sections are macro-gated.
- Useful runtime tests include DWARF unwinding through normal frames, leaf functions, signal frames, frames with expression-based CFA/register restores, and target-specific ABI cases.
- AArch64 configurations should cover signed return addresses, B-key augmentation, PC-diversified signing, MTE-tagged frames, and cross-unwind rejection.
- SPARC/SPARC64 and PPC64 should exercise window-save and TOC restoration paths respectively.
- Malformed CFI tests should verify `UNW_EBADFRAME` or `UNW_EBADREG` rather than undefined register mutation.
