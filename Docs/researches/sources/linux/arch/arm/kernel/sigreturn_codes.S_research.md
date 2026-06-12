# Research: sources/linux/arch/arm/kernel/sigreturn_codes.S

## Purpose
This file defines the raw instruction snippets copied into user-visible signal trampolines for `sigreturn`, `rt_sigreturn`, and FDPIC restorer bounce handling.

## Important APIs/data structures
- `sigreturn_codes`: exported read-only object containing all trampoline variants.
- Layout helper macros: `arm_slot`, `thumb_slot`, `arm_fdpic_slot`, `thumb_fdpic_slot`.
- Uses generated frame offsets such as `SIGFRAME_RC3_OFFSET` and `RT_SIGFRAME_RC3_OFFSET`.

## Control flow
There is no runtime control flow inside the kernel itself; this object is treated as data. The layout reserves fixed 12-byte slots for ARM/Thumb classic and realtime sigreturn snippets and larger fixed regions for FDPIC restorer bounce code. `signal.c` copies selected words from this blob either onto the user stack or into the randomized sigpage.

The code supports ARM, Thumb, and optional FDPIC function-descriptor restoration by loading a descriptor pointer from the frame, extracting the target PC and GOT (`r9`), and branching appropriately.

## Dependencies
- ARM syscall numbering from `<asm/unistd.h>`.
- Generated offset macros from `<asm/asm-offsets.h>`.
- Build config sensitivity to `CONFIG_CPU_THUMBONLY` and `CONFIG_ARM_THUMB`.

## Integration points
- Directly consumed by `signal.c` when constructing signal return paths.
- Depends on exact copy sizes and slot numbering used in `setup_return()`.

## Risks
- Layout is intentionally brittle; comments explicitly note `signal.c` is sensitive to exact arrangement.
- Any mismatch between slot math in C and object layout in assembly breaks signal return in subtle ways.

## Test/build signals
- Build signals include successful assembler offset generation and object emission.
- Runtime validation is successful classic/realtime signal return in ARM/Thumb and FDPIC environments.
