# Research: sources/linux/arch/sh/kernel/vsyscall/vsyscall.lds.S

## Purpose
- Defines the SH vsyscall binary layout and exported ABI symbols for the small userspace-visible helper image.

## Important APIs/Data Structures
- Key constructs are `ENTRY(__kernel_vsyscall)`, `SECTIONS`, and the exported symbol block that makes stub boundaries visible to the kernel/user ABI.
- Key assembler labels include __kernel_vsyscall, global.

## Control Flow
- The script fixes the placement of note/text data and symbol visibility so the assembled helper blob can be embedded and mapped consistently.

## Dependencies
- Includes architecture and kernel interfaces: asm/asm-offsets.h.
- Depends on the paired assembly stubs and the custom link in `arch/sh/kernel/vsyscall/Makefile`.

## Integration Points
- Shapes the embedded binary later mapped by `vsyscall.c` and referenced by `vsyscall-syscall.S`.

## Risks
- Any ABI drift in addresses or visibility breaks the userspace entry contract.

## Test/Build Signals
- File size is 85 lines, which is a rough signal of maintenance complexity and review surface.
- Build signals are linker success and presence of the exported vsyscall symbols expected by the embedding step.
