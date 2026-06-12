# Research: sources/linux/arch/sh/include/cpu-common/cpu/sigcontext.h

## Purpose
Defines the CPU-family signal context layout saved to user stacks during signal delivery.

## Important APIs/Data Structures
- Key data structures or typed layouts include `struct sigcontext`.
- Important macros and constants include `__ASM_CPU_SH2_SIGCONTEXT_H`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- The file mainly shapes runtime behavior indirectly by defining the register layouts, relocation values, or ABI constants that loaders, ptrace, and dump code obey.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- CPU-family headers in this subtree are typically consumed through higher-level `asm/` selector headers, so they depend on the active SH CPU family chosen at build time.

## Integration Points
- This CPU-specific header feeds the SH architecture selector headers, board support code, or drivers for the matching SoC family.
- User ABI consumers such as loaders, ptrace, signal delivery, core dumps, or debuggers rely on this contract staying stable.

## Risks
- ABI drift here can break loaders, core dumps, ptrace tools, or FDPIC/vDSO assumptions for existing binaries.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_CPU_SH2_SIGCONTEXT_H` without falling back to generic definitions.
- ABI-facing confidence comes from successful exec, signal delivery, core dumps, ptrace, or module loading on SH binaries that exercise the contract.
- File shape signal: this header is 18 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
