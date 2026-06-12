# Research: sources/llvm-project/libunwind/src/Registers.hpp

## Purpose

`Registers.hpp` models saved register sets for libunwind's supported processor targets. It gives the rest of libunwind a common interface for validating, reading, writing, naming, and jumping to architecture-specific register states while preserving each ABI's layout, register numbering, pointer-authentication details, and floating/vector register conventions.

## Important APIs/Data Structures

- `struct v128`: simple four-`uint32_t` container used to represent 128-bit vector registers.
- Architecture ID enum: `REGISTERS_X86`, `REGISTERS_X86_64`, `REGISTERS_PPC`, `REGISTERS_PPC64`, `REGISTERS_ARM64`, `REGISTERS_ARM`, `REGISTERS_OR1K`, `REGISTERS_MIPS_O32`, `REGISTERS_MIPS_NEWABI`, `REGISTERS_SPARC`, `REGISTERS_SPARC64`, `REGISTERS_HEXAGON`, `REGISTERS_RISCV`, `REGISTERS_VE`, `REGISTERS_S390X`, and `REGISTERS_LOONGARCH`.
- Per-target classes such as `Registers_x86`, `Registers_x86_64`, `Registers_ppc`, `Registers_ppc64`, `Registers_arm64`, `Registers_arm`, `Registers_or1k`, `Registers_mips_o32`, `Registers_mips_newabi`, `Registers_sparc`, `Registers_sparc64`, `Registers_hexagon`, `Registers_riscv`, `Registers_ve`, `Registers_s390x`, and `Registers_loongarch`.
- Common per-class API shape: constructors from `void *` context, `reg_t`, `link_reg_t`, `link_hardened_reg_arg_t`, `validRegister`, `getRegister`, `setRegister`, float/vector validity and accessors, `getRegisterName`, `jumpto`, `lastDwarfRegNum`, `getArch`, `getSP`/`setSP`, and `getIP`/`setIP`.
- Internal per-target storage structs mirror ABI context layout, often guarded by `static_assert(check_fit<..., unw_context_t>::does_fit)` and offset assertions.

## Control Flow

Each target block is enabled by a `_LIBUNWIND_TARGET_*` macro. A constructor copies raw saved context bytes into target-specific storage and, where applicable, copies floating-point or vector register areas from ABI-defined offsets. Default constructors zero the stored register state.

`validRegister`, `getRegister`, and `setRegister` map public libunwind register numbers and DWARF register numbers to fields in the internal storage. Float and vector methods do the same for FP/vector register files when the target supports them; unsupported accesses generally return false for validity and abort if called.

`jumpto` transfers execution to the stored register state through an external assembly helper or target-specific restore routine. SP and IP helpers provide the normalized interface used by the DWARF unwinder to simulate returning to the caller frame.

## Dependencies

- Includes `config.h`, `libunwind.h`, `libunwind_ext.h`, and `shadow_stack_unwind.h`.
- Includes `<sys/sysctl.h>` on Apple and `<sys/auxv.h>` when auxiliary-vector feature detection is enabled.
- Depends on external assembly helpers such as `__libunwind_Registers_x86_jumpto`, `__libunwind_Registers_x86_64_jumpto`, and `__libunwind_Registers_arm64_jumpto`.
- Uses target macro definitions and register constants from libunwind public/private headers.
- AArch64 authenticated unwinding depends on ptrauth-qualified types and ptrauth operations compiled through related configuration.

## Integration Points

- `DwarfInstructions.hpp` uses these classes as the `R` template parameter for register validation, restore, SP/IP mutation, architecture detection, and return-address handling.
- The cursor/context save and restore assembly code must match the exact field order and offset assumptions in these classes.
- Public libunwind APIs for getting and setting registers route through these accessors.
- Target-specific ABI features integrate here: x86/x86_64 CET jump targets, AArch64 pointer authentication and SME/ZA disabling, ARM VFP/iWMMX restore, SPARC64 window-cookie support, RISC-V cross-unwind width selection, and LoongArch FP-width behavior.
- `lastDwarfRegNum()` links parser bounds to per-target highest DWARF register definitions.

## Risks

- This header is highly macro-gated; many implementations are only compiled on their target architecture, so regressions can hide without cross-target builds.
- Register-number mappings are large switch statements or range checks, making off-by-one or ABI-number mistakes high impact.
- Context layout must stay synchronized with `unw_context_t` and assembly save/restore code; the static assertions catch size/offset drift only where present.
- Unsupported float/vector registers may abort when accessed despite a parser producing a location for them.
- AArch64 authenticated unwinding has subtle signing/resigning behavior in `getIP`, `setIP`, and link-register loading.
- Some target blocks include FIXME comments for incomplete hard-float, DSP, MSA, or vector support.

## Test/Build Signals

- Compile-time signals include target-matrix builds and `static_assert` checks that register classes fit into `unw_context_t`.
- Unit tests should verify `validRegister`, get/set round trips, SP/IP aliases, register names, and invalid-register failure behavior for each enabled target.
- Runtime unwind tests should verify `jumpto` and normal DWARF stepping through saved contexts on each architecture.
- Target-specific tests should include Windows x86_64 XMM handling, AArch64 PAuth/SME cases, ARM VFP save modes, SPARC64 stack-bias/window-cookie behavior, RISC-V 32/64-bit register width, and LoongArch floating-point width variants.
