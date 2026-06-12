# Research: sources/linux/arch/arm/include/asm/opcodes.h

## Purpose
Defines instruction encoding macros for ARM opcodes, letting low-level code emit architecture-specific opcodes in a portable header form.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `arm_check_condition`, `__opcode_to_mem_thumb32`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_OPCODES_H`, `ARM_OPCODE_CONDTEST_FAIL`, `ARM_OPCODE_CONDTEST_PASS`, `ARM_OPCODE_CONDTEST_UNCOND`, `___asm_opcode_swab32`, `___asm_opcode_swab16`, `___asm_opcode_swahb32`, `___asm_opcode_swahw32`, and 33 more.
- Extern symbols referenced or declared here include `arm_check_condition`, `__opcode_to_mem_thumb32`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_CPU_ENDIAN_BE8`, `CONFIG_CPU_ENDIAN_BE32`, `CONFIG_THUMB2_KERNEL`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `arm_check_condition`, `__opcode_to_mem_thumb32` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/linkage.h`, `linux/types.h`, `linux/swab.h`, `linux/stringify.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_CPU_ENDIAN_BE8`, `CONFIG_CPU_ENDIAN_BE32`, `CONFIG_THUMB2_KERNEL`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `arm_check_condition`, `__opcode_to_mem_thumb32`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `__ASM_ARM_OPCODES_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 3 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
