# Research: sources/linux/arch/powerpc/include/asm/jump_label.h

## Purpose
Implements PowerPC static-key/jump-label branch sites. It emits PPC-specific inline assembly and `__jump_table` metadata so runtime patching can turn nops into branches and vice versa.

## Important APIs/Data Structures
- `JUMP_ENTRY_TYPE` and `JUMP_LABEL_NOP_SIZE` describe jump-table entry format and instruction width.
- `arch_static_branch()` emits a nop-based patch site.
- `arch_static_branch_jump()` emits a branch-based patch site.
- The assembler-side `ARCH_STATIC_BRANCH` macro does the same for assembly sources.

## Control Flow
- At compile time, each site emits a local instruction plus a `__jump_table` record that links the site, branch target, and key address.
- Runtime static-key code patches the site instruction based on key state.
- The inline functions return `false` by falling through, or `true` by jumping to the labeled target after patching.

## Dependencies
- Depends on static-key infrastructure, feature-fixup entry encoding, and PPC assembler syntax.

## Integration Points
- Used by the generic jump-label/static-branch machinery throughout the kernel on PowerPC.

## Risks
- The emitted metadata and instruction sizes must exactly match the runtime patcher’s expectations.
- PPC branch-range or relocation mistakes would break patched control flow in hard-to-debug ways.

## Test/Build Signals
- Compile-time coverage is broad wherever static keys are used.
- Runtime validation needs static-key toggling and branch patching on both C and assembly call sites.
