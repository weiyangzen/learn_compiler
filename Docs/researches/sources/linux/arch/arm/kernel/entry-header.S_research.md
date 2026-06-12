# Research: sources/linux/arch/arm/kernel/entry-header.S

## Purpose
Defines the shared ARM entry/exit macros, constants, and register-frame conventions used by the architecture’s exception and syscall assembly files.

## Important APIs/Data Structures
Provides constants like `BAD_*`, `S_OFF`, and a large macro set including `zero_fp`, `alignment_trap`, `v7m_exception_*`, overflow checks, and register save/restore helpers. It relies on generated offsets such as `S_R0`, `PT_REGS_SIZE`, and thread-info fields.

## Control Flow
There is no standalone runtime entry point; the file contributes macro-expanded control flow to other `.S` files. Its logic governs how exceptions allocate stack frames, verify mode bits, restore user state, and handle ARMv7-M-specific entry/exit.

## Dependencies
Depends on `asm-offsets.h`, ARM assembler helper headers, thread-info layout, user-access assembly helpers, and optional v7-M support.

## Integration Points
Included directly by `entry-armv.S`, `entry-common.S`, `entry-ftrace.S`, and `entry-v7m.S`. It is the contract layer that keeps all entry code using the same frame format and safety checks.

## Risks
Because many assembly files inline these macros, a mistake here fans out across all exception and syscall paths. Offset mismatches or incorrect restoration logic can corrupt registers or return to the wrong mode.

## Test/Build Signals
Primary signal is successful assembly of all dependent entry files. Runtime confidence comes from stable exception return and user/kernel boundary behavior.
