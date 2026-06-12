# Research: sources/linux/tools/arch/loongarch/include/asm/orc_types.h

## Purpose
- Defines LoongArch ORC unwind metadata types shared by tools and kernel-style unwinder consumers.

## Important APIs/Data Structures
- `ORC_REG_*` constants name base registers used to recover previous stack, frame, and return-address state.
- `ORC_TYPE_*` constants classify unwind entries as undefined, end of stack, call frame, full regs, or partial regs.
- `struct orc_entry` stores signed offsets for SP, FP, and RA plus compact base-register, entry type, and signal-frame bitfields.

## Control Flow
- No runtime control flow exists; ORC generation and unwinding code populate or consume `struct orc_entry` arrays.
- The struct tells a consumer where previous frame state lives for a given instruction address.

## Dependencies
- Includes `<linux/types.h>` for `s16` and fixed-width types.
- The struct is excluded for assembler by `#ifndef __ASSEMBLER__`.

## Integration Points
- Used by LoongArch ORC unwinder generation/validation tooling and any runtime unwinder code sharing the format.
- Complements LoongArch instruction decoding when building reliable stack metadata.

## Risks
- Because this mirrors architecture ABI or kernel-side definitions for tools, local edits can silently desynchronize perf, KVM, or utility builds from the kernel contract.
- The packed bitfield widths are part of the ORC metadata contract; changing them breaks generated unwind tables.
- Incorrect register-base classification produces wrong call chains rather than immediate build failures.

## Test/Build Signals
- Build signal is successful preprocessing or compilation of a tool that includes this header; there is no standalone unit test in the file itself.
- Validation signal is successful ORC metadata generation and correct stack unwinding through normal and signal frames.
