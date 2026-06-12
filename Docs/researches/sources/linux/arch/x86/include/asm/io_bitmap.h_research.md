# Research: sources/linux/arch/x86/include/asm/io_bitmap.h

## Purpose
Defines the x86 task I/O-permission bitmap object and the small API for sharing, exiting, and updating the TSS I/O bitmap.

## Important APIs/Data Structures
- Exported or inline routines: `io_bitmap_share`, `io_bitmap_exit`, `native_tss_update_io_bitmap`, `tss_update_io_bitmap`
- Key data structures: structs `io_bitmap`, `task_struct`.
- Important macros/constants: `_ASM_X86_IOBITMAP_H`, `tss_update_io_bitmap`, `tss_invalidate_io_bitmap`

## Control Flow
Task lifecycle code shares or drops bitmap state via the helpers here, and the active CPU updates or invalidates the TSS bitmap through the native/paravirt-bound hooks.

## Dependencies
- Direct includes: `<linux/refcount.h>`, `<asm/processor.h>`, `<asm/paravirt.h>`.
- Build signal from the file itself: approximately 52 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by task/thread management and paravirt-aware TSS code when per-task I/O port permissions are in play.

## Risks
I/O bitmaps gate direct port access from tasks. Reference-count or TSS update errors can leak permissions or spuriously deny access.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
