# Research: sources/linux/arch/mips/include/asm/ftrace.h

## Purpose
more details. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Key structs include `struct dyn_arch_ftrace`. Inline helpers include `ftrace_call_adjust()`, `arch_syscall_match_sym_name()`. The macro surface is anchored by `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, `mcount`, `safe_load`, `safe_store`, `safe_load_code`, `safe_store_code`, `safe_load_stack`, `safe_store_stack`, `ARCH_HAS_SYSCALL_MATCH_SYM_NAME`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `ftrace_call_adjust()`, `arch_syscall_match_sym_name()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types. Compile-time variation is controlled by `CONFIG_FUNCTION_TRACER`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FTRACE_SYSCALLS`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 110 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
