# Research: sources/linux/arch/powerpc/include/asm/inst.h

## Purpose
Provides the common PowerPC instruction container API used by disassembly, patching, probing, and fault-tolerant instruction fetch paths. It normalizes 32-bit and prefixed 64-bit instruction handling.

## Important APIs/Data Structures
- `ppc_inst_t` is manipulated through helpers rather than directly.
- `get_user_instr()` and `__get_user_instr()` fetch user instructions, including prefixed instruction pairs on PPC64.
- Core helpers include `ppc_inst()`, `ppc_inst_prefix()`, `ppc_inst_val()`, `ppc_inst_suffix()`, `ppc_inst_read()`, `ppc_inst_prefixed()`, `ppc_inst_equal()`, `ppc_inst_len()`, `ppc_inst_next()`, `ppc_inst_as_ulong()`, and `ppc_inst_write()`.
- Fault-tolerant kernel fetch helpers: `__copy_inst_from_kernel_nofault()` and `copy_inst_from_kernel_nofault()`.

## Control Flow
- Fetch helpers first read the first 32-bit word, then, on PPC64, detect `OP_PREFIX` and fetch the suffix word when needed.
- Length and equality helpers branch on whether the instruction is prefixed.
- No-fault kernel reads reject non-kernel addresses up front and use `__get_kernel_nofault()` for safe access.

## Dependencies
- Depends on opcode definitions, register definitions, disassembly helpers, and uaccess helpers.
- Prefixed-instruction support is conditional on PPC64 or sparse-style checking.

## Integration Points
- Used by instruction patching, kprobes, ftrace, breakpoint code, and any subsystem that needs to inspect or rewrite PPC instructions safely.

## Risks
- Prefixed instruction handling doubles the state space and makes alignment/endianness bugs more likely.
- Fault-tolerant fetch paths are often used in exception or probe code, so mistakes can cascade into hard failures.

## Test/Build Signals
- Compile-time coverage is broad because many PPC instrumentation subsystems include this header.
- Runtime validation should include prefixed and non-prefixed instruction fetch/write paths plus no-fault access behavior.
