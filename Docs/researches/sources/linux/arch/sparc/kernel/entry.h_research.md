# Research: sources/linux/arch/sparc/kernel/entry.h

## Purpose
Declares the cross-file trap, interrupt, error, and patching interfaces shared by SPARC entry assembly and the higher-level C handlers. It is the contract surface that keeps trap frame layout, handler prototypes, and patch tables aligned.

## Important APIs/Data Structures
- SPARC32 side declares trap handlers like `do_hw_interrupt()`, `do_illegal_instruction()`, `do_fpd_trap()`, and floating-point save/load helpers.
- SPARC64 side declares syscall trace hooks, resume notifications, trap handlers, TLB/error reporting routines, and patch-range helpers for sun4v and M7 instruction rewrites.
- `struct cheetah_err_info` describes the exact memory layout used by assembly error handlers to log AFSR/AFAR and cache state.
- `struct ino_bucket` is documented as a trap-handler-consumed structure whose layout must match hand-coded assembly.

## Control Flow
- Not executable itself, but it defines the call boundaries from assembly entry code into C and back.
- The comments make explicit which structures and prototypes are part of an assembly-visible ABI.

## Dependencies
- Pulls in `asm/trap_block.h` and basic kernel headers.
- Mirrors symbols implemented in `entry.S`, `etrap_64.S`, `irq_64.c`, and various trap/error source files.

## Integration Points
- Central integration header for SPARC trap code, IRQ code, floating-point trap code, and runtime patching logic.
- `ino_bucket` and error-log layout are shared with assembly vector and error handlers.

## Risks
- Layout drift is the main hazard: comments explicitly warn that assembly knows the precise structure offsets.
- Prototype mismatches would not always fail loudly because assembly callers bypass type checking.

## Test/Build Signals
- Successful compilation of both SPARC32 and SPARC64 entry/trap sources is the primary build signal.
- Runtime trust signals are correct stack unwinding, IRQ delivery, and error-report decoding across assembly/C boundaries.
